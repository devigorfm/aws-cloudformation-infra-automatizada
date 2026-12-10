# 🏗️ Infraestrutura Automatizada com AWS CloudFormation

Repositório criado para o desafio da **DIO**, com anotações e insights da prática de **automatizar uma infraestrutura completa** na AWS usando **CloudFormation**. Com um único template, a stack cria rede, segurança, balanceador de carga e servidores web que escalam sozinhos.

---

## 📌 Sumário

1. [Objetivo do laboratório](#-objetivo-do-laboratório)
2. [Arquitetura](#-arquitetura)
3. [Recursos criados](#-recursos-criados)
4. [Conceitos aplicados](#-conceitos-aplicados)
5. [Como implantar](#-como-implantar)
6. [Testando a automação](#-testando-a-automação)
7. [Atualizando a stack com Change Sets](#-atualizando-a-stack-com-change-sets)
8. [Custos e limpeza](#-custos-e-limpeza)
9. [Insights e aprendizados](#-insights-e-aprendizados)
10. [Referências](#-referências)

---

## 🎯 Objetivo do laboratório

Montar **sem nenhum clique manual** um ambiente web altamente disponível:

- uma **VPC própria** com duas subnets públicas em **zonas de disponibilidade diferentes**;
- um **Application Load Balancer (ALB)** distribuindo o tráfego;
- um **Auto Scaling Group** que mantém os servidores rodando e cria novos quando a CPU sobe;
- servidores **configurados automaticamente** na inicialização (Apache instalado via *UserData*).

Tudo isso está no arquivo [`template/infra-web.yaml`](template/infra-web.yaml), validado com o [`cfn-lint`](https://github.com/aws-cloudformation/cfn-lint).

---

## 🗺️ Arquitetura

```mermaid
flowchart TB
    U((Usuário)) -->|HTTP :80| ALB[Application Load Balancer]

    subgraph VPC["VPC 10.0.0.0/16"]
        IGW[Internet Gateway]
        subgraph AZA["AZ A - Subnet 10.0.0.0/24"]
            EC2A[EC2 Apache]
        end
        subgraph AZB["AZ B - Subnet 10.0.1.0/24"]
            EC2B[EC2 Apache]
        end
        ALB --> EC2A
        ALB --> EC2B
    end

    IGW --- ALB
    ASG{{Auto Scaling Group<br/>min 1 · max 4 · CPU 50%}} -.gerencia.-> EC2A
    ASG -.gerencia.-> EC2B
```

---

## 🧱 Recursos criados

| Camada | Recurso | Função |
|---|---|---|
| **Rede** | `AWS::EC2::VPC` | Rede isolada do projeto |
| | `AWS::EC2::InternetGateway` + `VPCGatewayAttachment` | Saída e entrada de internet |
| | 2 × `AWS::EC2::Subnet` | Subnets públicas em AZs diferentes |
| | `AWS::EC2::RouteTable` + `Route` + associações | Rota `0.0.0.0/0` para o Internet Gateway |
| **Segurança** | `SgLoadBalancer` | Libera a porta 80 da internet para o ALB |
| | `SgServidoresWeb` | Libera a porta 80 **somente** a partir do ALB |
| | `AWS::IAM::Role` + `InstanceProfile` | Acesso às instâncias pelo **Session Manager** (sem abrir SSH) |
| **Computação** | `AWS::EC2::LaunchTemplate` | "Molde" das instâncias: AMI, tipo, SG e script de inicialização |
| | `AWS::AutoScaling::AutoScalingGroup` | Mantém de 1 a 4 instâncias saudáveis |
| | `AWS::AutoScaling::ScalingPolicy` | Escala para manter a CPU média em 50% |
| **Balanceamento** | `LoadBalancer` + `TargetGroup` + `Listener` | Distribui o tráfego e faz *health check* |

### Parâmetros

| Parâmetro | Padrão | Descrição |
|---|---|---|
| `NomeProjeto` | `dio-infra-web` | Prefixo dos nomes e tags |
| `TipoInstancia` | `t3.micro` | `t2.micro`, `t3.micro` ou `t3.small` |
| `CapacidadeDesejada` | `2` | Quantas instâncias manter (1 a 4) |
| `CidrVpc` | `10.0.0.0/16` | Faixa de IPs da VPC |
| `AmiId` | Amazon Linux 2023 mais recente | Buscada automaticamente no **SSM Parameter Store** |

### Outputs

| Output | Conteúdo |
|---|---|
| `UrlAplicacao` | Endereço público do Load Balancer (é só abrir no navegador) |
| `VpcId` | ID da VPC (exportado para outras stacks) |
| `Subnets` | IDs das subnets públicas |
| `NomeAutoScaling` | Nome do Auto Scaling Group |

---

## 🧠 Conceitos aplicados

| Conceito | Onde aparece no template |
|---|---|
| **Parâmetros tipados do SSM** | `AmiId` usa `AWS::SSM::Parameter::Value<...>` para sempre pegar a AMI mais nova, sem fixar IDs por região |
| **`!GetAZs` + `!Select`** | Escolhe as duas primeiras zonas da região automaticamente |
| **`!Cidr`** | Calcula os blocos das subnets a partir do CIDR da VPC |
| **`!Sub` com bloco multilinha** | Monta o script de *UserData* inserindo o nome do projeto |
| **`Fn::Base64`** | Codifica o *UserData*, exigido pelo EC2 |
| **`DependsOn`** | Garante que a rota de internet exista antes do ALB e das instâncias |
| **`!GetAtt`** | Pega o ARN do *instance profile*, a versão do Launch Template e o DNS do ALB |
| **Security Group referenciando outro SG** | Servidores só aceitam tráfego vindo do ALB |
| **IMDSv2** (`HttpTokens: required`) | Metadados da instância protegidos por token |

---

## 🚀 Como implantar

### Pelo console

1. Abra **CloudFormation → Create stack → With new resources (standard)**.
2. Envie o arquivo `template/infra-web.yaml`.
3. Nomeie a stack (ex.: `dio-infra-web`) e revise os parâmetros.
4. Na última tela, marque **"I acknowledge that AWS CloudFormation might create IAM resources"** (o template cria uma IAM Role).
5. Clique em **Submit** e acompanhe a aba **Events** até `CREATE_COMPLETE` (leva alguns minutos).
6. Na aba **Outputs**, abra o link de `UrlAplicacao`.

### Pelo AWS CLI

```bash
# Validar o template
aws cloudformation validate-template \
  --template-body file://template/infra-web.yaml

# Criar ou atualizar a stack
aws cloudformation deploy \
  --template-file template/infra-web.yaml \
  --stack-name dio-infra-web \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides CapacidadeDesejada=2 TipoInstancia=t3.micro

# Pegar a URL da aplicação
aws cloudformation describe-stacks \
  --stack-name dio-infra-web \
  --query "Stacks[0].Outputs[?OutputKey=='UrlAplicacao'].OutputValue" \
  --output text
```

> ⚠️ O `--capabilities CAPABILITY_IAM` é obrigatório porque a stack cria uma IAM Role.

---

## 🧪 Testando a automação

1. **Balanceamento**: atualize a página do `UrlAplicacao` várias vezes. O ID da instância e a zona de disponibilidade mudam, mostrando que o ALB está distribuindo as requisições.
2. **Auto-recuperação**: no console do EC2, encerre (*terminate*) uma das instâncias. Em poucos minutos o Auto Scaling percebe a falha e cria outra sozinho.
3. **Escalabilidade**: conecte-se a uma instância pelo **Session Manager** e gere carga de CPU (ex.: `yes > /dev/null &`). Quando a média passar de 50%, o Auto Scaling cria novas instâncias.
4. **Acesso seguro**: tente acessar o IP público de uma instância diretamente na porta 80. A conexão é recusada, porque o Security Group só aceita tráfego do ALB.

### Capturas de tela

> As imagens ficam na pasta [`/images`](images/).

| Etapa | Imagem |
|---|---|
| Stack em `CREATE_COMPLETE` | `images/01-create-complete.png` |
| Página servida pelo ALB | `images/02-aplicacao.png` |
| Instâncias no Auto Scaling | `images/03-auto-scaling.png` |

---

## 🔄 Atualizando a stack com Change Sets

Para mudar algo (ex.: `CapacidadeDesejada` de 2 para 3) com segurança:

```bash
aws cloudformation create-change-set \
  --stack-name dio-infra-web \
  --change-set-name aumentar-capacidade \
  --use-previous-template \
  --capabilities CAPABILITY_IAM \
  --parameters ParameterKey=CapacidadeDesejada,ParameterValue=3 \
               ParameterKey=NomeProjeto,UsePreviousValue=true \
               ParameterKey=TipoInstancia,UsePreviousValue=true \
               ParameterKey=CidrVpc,UsePreviousValue=true \
               ParameterKey=AmiId,UsePreviousValue=true

# Revisar o que vai mudar
aws cloudformation describe-change-set \
  --stack-name dio-infra-web --change-set-name aumentar-capacidade

# Aplicar
aws cloudformation execute-change-set \
  --stack-name dio-infra-web --change-set-name aumentar-capacidade
```

> 💡 No resultado do `describe-change-set`, a coluna **Replacement** indica se o recurso será **substituído** (apagado e recriado). Isso é essencial para não perder dados sem querer.

---

## 💰 Custos e limpeza

Diferente de um laboratório só com S3, **esta stack gera cobrança enquanto estiver ativa**:

- **Application Load Balancer**: cobrado por hora e por uso (LCU);
- **Instâncias EC2**: cobradas por hora (`t2.micro`/`t3.micro` podem entrar no *free tier*, conforme a conta);
- **IPs públicos IPv4**: cobrados por hora para cada instância.

Ao terminar os testes, **apague a stack**. O CloudFormation remove tudo na ordem certa:

```bash
aws cloudformation delete-stack --stack-name dio-infra-web
aws cloudformation wait stack-delete-complete --stack-name dio-infra-web
```

---

## 💡 Insights e aprendizados

- Com **um único arquivo**, cerca de 20 recursos interligados sobem na ordem correta. O CloudFormation resolve as dependências sozinho a partir de `!Ref` e `!GetAtt`.
- O parâmetro do tipo **SSM** para a AMI evita o problema clássico de "AMI não existe nesta região".
- `!Cidr` e `!GetAZs` deixam o template **portável** entre regiões sem nenhuma alteração.
- O **Launch Template + Auto Scaling** transforma servidores em algo descartável: se uma instância cai, outra igual nasce automaticamente.
- Fazer um Security Group **referenciar outro** é mais seguro e mais simples do que liberar faixas de IP.
- O **Session Manager** dispensa chave SSH e porta 22 aberta, o que reduz bastante a superfície de ataque.
- A ordem de criação importa: sem o `DependsOn` na rota, as instâncias podiam subir antes de ter internet e falhar na instalação do Apache.
- Infraestrutura que gera custo por hora exige disciplina: **deletar a stack** ao final virou parte do processo.

### Possíveis melhorias

- [ ] Mover as instâncias para **subnets privadas** com um **NAT Gateway**
- [ ] Adicionar **HTTPS** com um certificado do **ACM** no ALB
- [ ] Criar **alarmes no CloudWatch** com notificação por **SNS**
- [ ] Adicionar um banco **RDS** em subnets privadas
- [ ] Dividir o template em **Nested Stacks** (rede, segurança e aplicação)
- [ ] Automatizar o deploy com **GitHub Actions** a cada *push*

---

## 📖 Referências

- [Documentação oficial do AWS CloudFormation](https://docs.aws.amazon.com/cloudformation/)
- [Referência de tipos de recursos](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
- [Parâmetros do SSM em templates](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/parameters-section-structure.html)
- [Auto Scaling com Target Tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html)
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint)

---

Feito como parte do bootcamp da **DIO** 🚀
