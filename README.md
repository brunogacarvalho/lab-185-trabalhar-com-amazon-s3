# Lab 22 - Lab 185 - Trabalhar com o Amazon S3

Documentação do laboratório prático **Trabalhar com o Amazon S3**, realizado durante o programa **AWS re/Start** em parceria com a **Escola da Nuvem**.

## 1. Problema / Contexto

Quando uma empresa contrata parceiros externos para atualizar imagens de produtos em um bucket do Amazon S3, surgem dois desafios principais: restringir o acesso do parceiro apenas à pasta específica de imagens (impedindo que ele altere permissões do bucket ou publique arquivos por engano) e manter a equipe administrativa avisada automaticamente sempre que novos arquivos forem adicionados ou removidos.

O desafio deste laboratório foi configurar um ambiente seguro de compartilhamento de mídia para o usuário externo `mediacouser`, validar seus limites de permissão no console e na CLI, e integrar notificações automáticas por e-mail via Amazon SNS.

## 2. Objetivo

Provisionar um bucket no **Amazon S3** via **AWS CLI**, validar as permissões restritas do grupo e usuário **AWS IAM** (`mediacouser`), configurar notificações de eventos (`ObjectCreated` e `ObjectRemoved`) para um tópico do **Amazon SNS** com assinatura por e-mail e testar operações autorizadas e não autorizadas via linha de comando.

## 3. Solução

A arquitetura de compartilhamento e monitoramento foi implementada em quatro etapas principais:

- **Provisionamento e Carga Inicial (`CLI Host`):** Criação do bucket `cafe-bgac123` na região `us-west-2` com `aws s3 mb` e sincronização das imagens iniciais para o prefixo `images/` utilizando `aws s3 sync`.
- **Controle de Acesso Granular (`AWS IAM`):** Análise do grupo `mediaco` e da política `mediaCoPolicy`, validando que o usuário externo `mediacouser` possui permissão de leitura, escrita e exclusão exclusivamente dentro de `cafe-*/images/*`, enquanto tentativas de alterar permissões do bucket ou aplicar ACLs públicas são bloqueadas (`AccessDenied`).
- **Notificações Orientadas a Eventos (`Amazon SNS`):** Criação do tópico `s3NotificationTopic` com política de acesso autorizando o serviço `s3.amazonaws.com` a publicar eventos filtrados pelo prefixo `images/`, com confirmação de assinatura via e-mail.
- **Validação Ponta a Ponta via `aws s3api`:** Configuração das credenciais do `mediacouser` na AWS CLI para testar upload (`put-object`), download (`get-object`), exclusão (`delete-object`) — disparando os alertas por e-mail — e bloqueio de ACL pública (`put-object-acl`).

## 4. Ferramentas

- **Amazon S3 e S3 Event Notifications:** Bucket `cafe-bgac123` com filtro de eventos por prefixo (`images/`) para criação e remoção de objetos.
- **AWS IAM:** Gerenciamento de permissões baseadas em grupo (`mediaco`), política inline (`mediaCoPolicy`) e credenciais de acesso do usuário `mediacouser`.
- **Amazon SNS:** Tópico `s3NotificationTopic` configurado com política baseada em recursos (`aws:SourceArn`) e assinatura via protocolo `EMAIL`.
- **AWS CLI (`aws s3` e `aws s3api`):** Comandos `mb`, `sync`, `ls`, `put-bucket-notification-configuration`, `put-object`, `get-object`, `delete-object` e `put-object-acl`.
- **Amazon EC2 e EC2 Instance Connect:** Instância administrativa `CLI Host` utilizada para configuração e testes via terminal Linux.

## 5. Resultado

Todo o fluxo de compartilhamento seguro e notificação automática foi validado com sucesso:
- O bucket `cafe-bgac123` recebeu as imagens iniciais sob o prefixo `images/` e manteve o isolamento contra alterações indevidas de segurança.
- Tanto no Console da AWS quanto na AWS CLI, o usuário `mediacouser` conseguiu gerenciar arquivos dentro de `images/`, mas teve negadas as tentativas de acessar `GetBucketPublicAccessBlock` e executar `PutObjectAcl --acl public-read`.
- Os eventos `ObjectCreated:Put` e `ObjectRemoved:Delete` dispararam notificações JSON detalhadas diretamente para o e-mail inscrito no tópico `s3NotificationTopic`, enquanto operações de leitura (`get-object`) não geraram alertas desnecessários.

### Evidências

#### Objetos armazenados no prefixo images/ do bucket Amazon S3
![Objetos na pasta images do bucket S3](images/01_s3_bucket_and_images_console.png)

#### Bloqueio de acesso às configurações de permissão do bucket para o mediacouser
![Acesso negado nas permissões do bucket](images/02_iam_mediaco_permissions_denied.png)

#### Tópico s3NotificationTopic no Amazon SNS com assinatura de e-mail confirmada
![Assinatura confirmada no Amazon SNS](images/03_sns_topic_subscription_confirmed.png)

#### Testes de eventos S3 e bloqueio de PutObjectAcl via AWS CLI
![Comandos s3api e erro AccessDenied no terminal](images/04_cli_s3_events_and_acl_denied.png)

## 6. Aprendizados

- **Princípio do menor privilégio aplicado a prefixos S3:** É possível permitir que colaboradores externos adicionem e removam arquivos em uma pasta específica (`cafe-*/images/*`) sem conceder acesso administrativo ao bucket inteiro ou permitir que alterem o *Block Public Access*.
- **Política de acesso no tópico SNS:** Para que o Amazon S3 consiga publicar notificações em um tópico SNS, é obrigatório incluir uma *Access Policy* no tópico autorizando o principal `s3.amazonaws.com` com a condição `aws:SourceArn` apontando para o ARN do bucket.
- **Filtragem de eventos evita ruído:** Configurar o filtro de prefixo (`images/`) e restringir os eventos apenas a `s3:ObjectCreated:*` e `s3:ObjectRemoved:*` garante que o administrador receba notificações apenas quando houver alteração real nos arquivos de mídia, ignorando leituras (`GetObject`).

## 7. Conteúdos Interativos

Acesse a [página do laboratório](https://brunogacarvalho.github.io/lab-185-trabalhar-com-amazon-s3/) para revisar os principais conceitos por meio de 8 flashcards interativos.

## 8. Créditos

Laboratório realizado durante a formação em Computação em Nuvem (AWS re/Start) da **Escola da Nuvem**.

- Professor: [Raphael Ohlsen](https://br.linkedin.com/in/raphael-ohlsen)
- Instituição: [Escola da Nuvem](https://escoladanuvem.org/) | [LinkedIn da Escola da Nuvem](https://www.linkedin.com/school/escola-da-nuvem/)

Laboratório realizado como parte da formação em Computação em Nuvem AWS.
