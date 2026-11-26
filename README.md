# Atividade Individual 1 - Serverless (Rota Vital)

Função HTTP serverless desenvolvida em Python 3.12 para gerar guias de transporte de bolsas de sangue a partir de requisições do sistema Rota Vital.

# Caminho Escolhido
**Caminho A (Execução Local com AWS SAM CLI e Docker Desktop)**, utilizando o runtime Python 3.12.

# Como Executar o Projeto

  **Pré-requisitos**
    - Docker Desktop em execução
    - AWS SAM CLI instalado

# Passos para rodar
1. **Compilar o projeto:**
   ```bash
   sam build --use-container

# Respostas às Perguntas

  **1. Por que a primeira invocação demorou mais que a segunda? O que acontece na fase de Init?**
    Na primeira execução ocorre o Cold Start (partida a frio). Durante a fase de Init, o ambiente precisa subir o container isolado, carregar o runtime do Python 3.12 e executar todo o código que fica fora da função principal (lambda_handler), como a importação das bibliotecas (json e time) e a inicialização da variável global contador = 0. Nos testes realizados, a primeira chamada teve Init Duration de 2.83 ms e duração total de 396.86 ms. Na segunda invocação, o tempo total caiu para 201.61 ms (e chegou a 3.46 ms quando o container já estava aquecido no start-api), pois a fase de inicialização não precisou ser repetida.

  **2. O que o campo invocacaoNesteAmbiente mostrou com e sem reaproveitamento? O que isso diz sobre guardar estado numa variável global da função?**
    Quando cada invocação cria um container novo (como observado no sam local invoke), o valor de invocacaoNesteAmbiente sempre retorna 1, pois a memória é zerada a cada execução. Já quando o ambiente é mantido ativo e reaproveitado entre requisições (no sam local start-api), o contador passa a incrementar (1, 2, 3), mostrando que a variável global sobreviveu na memória daquele container. Isso demonstra que não se deve confiar em variáveis globais ou memória local para guardar estado em funções serverless, porque o provedor pode destruir ambientes ociosos ou subir novas instâncias paralelas a qualquer momento. Dados que precisam persistir devem ser salvos em bancos de dados externos.

  **3. O que aconteceu com demorar = true? Qual é o tempo máximo de uma execução no Lambda, e o que fazer com um trabalho mais longo?**
    Ao enviar "demorar": true, a função executa time.sleep(5), ultrapassando o limite de 3 segundos configurado inicialmente no template.yaml. Com isso, o ambiente interrompeu a execução forçadamente por timeout (3000.00 ms) e retornou erro HTTP 502 (Internal server error). Depois de alterar o Timeout para 10 segundos e refazer o build, a função conseguiu finalizar o processamento em 5149.93 ms e devolveu a guia com status 201. No AWS Lambda, o tempo máximo configurável para uma execução é de 15 minutos (900 segundos). Para tarefas mais longas que isso, o ideal é processar de forma assíncrona usando filas (como o Amazon SQS), dividir o fluxo em etapas menores orquestradas pelo AWS Step Functions ou rodar em containers/serviços de processamento em lote (como ECS ou AWS Batch).

  **4. Cálculo de custo para 1 milhão de execuções (128 MB e 100 ms)**
    Considerando os valores de us-east-1 (US$ 0,20 por milhão de requisições e US$ 0,0000166667 por GB-s):
    
    -Memória convertida para GB: 128MB/1024=0,125GB
    -Tempo convertido para segundos: 100ms=0,1s
    -Consumo total em GB-s: 1.000.0000,125GB0,1s=12.500GB-s
    -Custo pelas requisições: $1 \times \text{US\$ } 0,20 = \text{US\$ } 0,20$
    -Custo pela computação: $12.500\text{ GB-s} \times \text{US\$ } 0,0000166667 = \text{US\$ } 0,20833375$ (aprox. $\text{US\$ } 0,21$)
    -Custo Total: $\text{US\$ } 0,20 + \text{US\$ } 0,2083 = \mathbf{\text{US\$ } 0,4083}$ (cerca de US$ 0,41).


  **5. Em que parte do Rota Vital uma função assim faria sentido, e em qual não faria?**
    -Onde faz sentido: Em operações pontuais, rápidas e orientadas a eventos, como gerar a guia de transporte assim que um pedido de bolsa de sangue é aprovado, validar payloads de entrada ou disparar notificações (e-mail/SMS/push) de atualização de status para os hospitais.

    -Onde não faria sentido: Em funcionalidades que exigem conexões contínuas e persistentes de baixa latência constante — como o rastreamento GPS em tempo real via WebSockets das ambulâncias durante o trajeto — ou em rotinas pesadas de consolidação de relatórios analíticos que levem mais de 15 minutos para rodar.

# Evidencia em vídeo
  **https://drive.google.com/file/d/1yEx0h3O_YqHJRRNVZUvDxSE7loCZPqls/view?usp=sharing**

# Uso de IA
  -Ferramenta utilizada: Google Gemini.

  -Finalidade: Apoio na configuração do ambiente local no Windows/PowerShell (uso da flag --use-container para compatibilidade com o runtime Python 3.12 e ajuste de sintaxe do curl.exe), além de auxílio na estruturação do README.md e revisão dos conceitos de ciclo de vida serverless.

  -Como foi validado: Todo o código da função (hello_world/app.py), o template (template.yaml) e o arquivo de evento (events/pedido.json) foram editados manualmente e testados localmente passo a passo, com os resultados reais registrados nos prints da pasta evidencias/.