# Análise De Perfil de Imóveis AIR BNB no Rio de Janeiro
Análise de dados de hospedagens de imóveis presentes no Air BNB


# Sobre o projeto

Esse é o projeto resultado no módulo 1 do curso de Data Analytics da Digital College em Fortaleza - CE.
O objetivo do projeto consiste em minerar dados disponibilizados pelo Air BNB no Rio de Janeiro até Setembro de 2026 (https://insideairbnb.com/pt/get-the-data/) e responder as seguintes perguntas de negócio:

- Quais bairros têm poucos imóveis e alta demanda;
- Quais bairros concentram imóveis de alto valor;
- Existe concentração geográfica de determinados tipos de imóveis? (mapear concentrações de imóveis por tipo);
- Quais regiões apresentam oportunidade de expansão? (mapear localidades sem ou com pouca oferta de imóveis);
  

A aplicação consiste em uma pesquisa de preferência de games, onde os dados são coletados no app mobile, e depois são listados no app web, que também apresenta um dashboard com gráficos baseados nestes dados.

## Layout mobile
![Mobile 1](https://github.com/acenelio/assets/raw/main/sds1/mobile1.png) ![Mobile 2](https://github.com/acenelio/assets/raw/main/sds1/mobile2.png)

## Layout web
![Web 1](https://github.com/acenelio/assets/raw/main/sds1/web1.png)

![Web 2](https://github.com/acenelio/assets/raw/main/sds1/web2.png)

## Modelo conceitual
![Modelo Conceitual](https://github.com/acenelio/assets/raw/main/sds1/modelo-conceitual.png)

# Tecnologias utilizadas
## Back end
- Java
- Spring Boot
- JPA / Hibernate
- Maven
## Front end
- HTML / CSS / JS / TypeScript
- ReactJS
- React Native
- Apex Charts
- Expo
## Implantação em produção
- Back end: Heroku
- Front end web: Netlify
- Banco de dados: Postgresql

# Como executar o projeto

## Back end
Pré-requisitos: Java 11

```bash
# clonar repositório
git clone https://github.com/devsuperior/sds1-wmazoni

# entrar na pasta do projeto back end
cd backend

# executar o projeto
./mvnw spring-boot:run
```

## Front end web
Pré-requisitos: npm / yarn

```bash
# clonar repositório
git clone https://github.com/devsuperior/sds1-wmazoni

# entrar na pasta do projeto front end web
cd front-web

# instalar dependências
yarn install

# executar o projeto
yarn start
```

# Autor

Rodrigo Henrique da Silva Pimentel

https://www.linkedin.com/in/orodrigopimentel
