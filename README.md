

# 🚀 Symfony + Vite Skeleton

Um **template base** para iniciar projetos Symfony com **Vite integrado**, de forma rápida, organizada e moderna.

Ideal para evitar repetição de setup em novos projetos e padronizar estrutura entre times.
Sinta-se livre para ajustar nome, descrição ou comandos conforme sua estrutura real.

---

## ✅ O que já vem pronto?

✔ Symfony 7 instalado
✔ Vite configurado (JS/TS + CSS + Hot Reload)
✔ Estrutura inicial de controllers/views
✔ Configuração de build/asset pronta para produção
✔ Scripts para facilitar o desenvolvimento

---

## 📁 Estrutura básica

```
├── assets/         # Código frontend (JS/TS, CSS, etc)
├── bin/            # Comandos cli
├── config/
├── migrations/     # pasta responsável para updates da estrutura do bancos de dados
├── public/         # Arquivos públicos (index.php, build do Vite, etc)
├── src/            # Código PHP (controllers, services, etc)
├── templates/      # Views Twig
├── tests/          # pasta responsável por incluir os tests unitários ou features ou end-to-end (cypress, selenium etc...)
├── translations/   # pasta responsável por incluir as versões de linguagem da aplicação (ex: pt-br)
├── var/            # Cache / Logs
├── vendor/
├── .env
├── .env.dev
├── .env.test
├── .gitignore
├── composer.json
├── package.json
├── phpunit.dist.xml
├── README.md
├── symfony.lock
├── vite.config.js
```

---

## 🧪 Pré-requisitos

* PHP 8.3+
* Composer
* Node.js + npm/yarn/pnpm
* Symfony CLI (opcional, mas recomendado)

---

## ⚙️ Instalação

```bash
composer install
npm install   # ou yarn / pnpm
```

---

## ▶ Executando em modo desenvolvimento

```bash
symfony server:start   # inicia o servidor PHP
npm run dev        # inicia o Vite com HMR
```

Acesse: [http://127.0.0.1:8000](http://127.0.0.1:8000)

---

## 🏗 Build para produção

```bash
npm run build   # compila assets
php bin/console cache:clear --env=prod --no-debug
```

---

## 🎯 Objetivo deste template

Este skeleton serve para:

✅ Evitar repetição de configuração entre projetos
✅ Ter um ponto de partida consistente
✅ Ganhar velocidade no kickstart de novas apps
✅ Manter Symfony moderno usando Vite (em vez de Webpack Encore)

---

## 🧩 Próximos passos (sugestões)

Você pode adaptar este skeleton para incluir:

* Autenticação pronta (Symfony Security)
* Docker
* Tailwind / Bootstrap / Sass
* Estrutura de módulos/domínios
* API Platform ou GraphQL
* Testes automatizados

---

## 🤝 Contribuição

Se quiser melhorar este skeleton (melhor configuração Vite, novas features, etc), fique à vontade para abrir PR ou sugestão.

---

## 📄 Licença

Use livremente – este projeto é apenas um template para acelerar o seu fluxo de trabalho.

---
