# ci-cd-teste-exemplo

Quando envio uma mudança, o GitHub roda os testes sozinho. Se passarem, ele gera o relatório; se falharem, não gera.

## O que eu fiz

A base do projeto e os testes de exemplo são do professor. Eu fiz:

- o pipeline do GitHub Actions: `.github/workflows/`
- o relatório Allure
- o `Jenkinsfile`
- o `Dockerfile`

## Pré-requisitos

- Node.js 18, 20 ou 22
- Docker, só para rodar em container

## Instalação

```bash
git clone https://github.com/jasonsilvadev-ctrl/ci-cd-teste-exemplo.git
cd ci-cd-teste-exemplo
npm install
```

## Execução

```bash
# Rodar os testes
npx cypress run

# Abrir o relatório da última execução
npm run report

# Rodar os testes no Docker
npm run docker:test
```
