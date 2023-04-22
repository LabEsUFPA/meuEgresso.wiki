# Configuração do SonarCloud Local

Este guia irá ajudá-lo a configurar o SonarCloud localmente usando o Docker. O SonarCloud é uma plataforma de análise de código-fonte que permite melhorar a qualidade do seu código e garantir a segurança do seu aplicativo.

## Requisitos

- Docker instalado no seu computador
- PostgreSQL instalado no seu computador

## Passo 1: Criar o banco de dados e o usuário no PostgreSQL

1. Abra o terminal e execute o seguinte comando para acessar o PostgreSQL:

   ```
   psql -U postgres
   ```

2. Quando solicitado, insira a senha do usuário "postgres".

3. Crie o banco de dados "sonarqube" com o seguinte comando:

   ```
   CREATE DATABASE sonarqube;
   ```

4. Crie o usuário "sonarqube" com o seguinte comando:

   ```
   CREATE USER sonarqube WITH ENCRYPTED PASSWORD 'sonarqube';
   ```

5. Dê ao usuário "sonarqube" privilégios para acessar o banco de dados "sonarqube":

   ```
   GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonarqube;
   ```

6. Saia do PostgreSQL com o comando:

   ```
   \q
   ```

## Passo 2: Executar o SonarQube usando o Docker

1. Abra o terminal e execute o seguinte comando para baixar a imagem do SonarQube:

   ```
   docker pull sonarqube
   ```

2. Após a conclusão do download, execute o seguinte comando para executar o SonarQube como um contêiner do Docker:

   ```
   docker run -d --name sonarqube \
       -p 9000:9000 \
       -e SONAR_JDBC_URL=jdbc:postgresql://localhost/sonarqube \
       -e SONAR_JDBC_USERNAME=sonarqube \
       -e SONAR_JDBC_PASSWORD=sonarqube \
       -v sonarqube_data:/opt/sonarqube/data \
       -v sonarqube_extensions:/opt/sonarqube/extensions \
       -v sonarqube_logs:/opt/sonarqube/logs \
       sonarqube
   ```

   Este comando irá executar o SonarQube em segundo plano, mapear a porta 9000 do contêiner para a porta 9000 do seu computador, configurar a conexão com o banco de dados e criar volumes para armazenar dados, extensões e logs do SonarQube.

## Passo 3: Acessar o SonarQube

1. Abra seu navegador e acesse `http://localhost:9000`.

2. Faça login com as credenciais padrão:
   - Usuário: `admin`
   - Senha: `admin`

3. Após o login, você pode começar a usar o SonarQube para analisar projetos e melhorar a qualidade do seu código.

## Conclusão

Parabéns! Você configurou com sucesso o SonarCloud localmente usando o Docker e o PostgreSQL. Agora você pode começar a analisar projetos e melhorar a qualidade do seu código-fonte.