# CI/CD com GitHub Actions

Integrar testes Appium ao pipeline de CI/CD garante que regressões sejam detectadas automaticamente a cada Pull Request. Esta aula mostra como configurar o GitHub Actions para rodar testes Appium com um emulador Android.

## Visão Geral

```
Push/PR ──▶ GitHub Actions ──▶ Inicia emulador ──▶ Inicia Appium ──▶ Roda testes ──▶ Publica relatório
```

## Workflow Básico — Android

Crie o arquivo `.github/workflows/appium-tests.yml`:

```yaml
name: Testes Appium Android

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  testes-android:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout do repositório
        uses: actions/checkout@v4

      - name: Configurar Java 11
        uses: actions/setup-java@v4
        with:
          java-version: '11'
          distribution: 'temurin'

      - name: Configurar Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'

      - name: Instalar Appium 2
        run: |
          npm install -g appium
          appium driver install uiautomator2

      - name: Iniciar Appium Server
        run: appium &
        # O & coloca o servidor em background

      - name: Habilitar KVM (aceleração do emulador)
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"' \
            | sudo tee /etc/udev/rules.d/99-kvm4all.rules
          sudo udevadm control --reload-rules
          sudo udevadm trigger --name-match=kvm

      - name: Iniciar Emulador Android
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 33
          arch: x86_64
          profile: pixel_6
          script: mvn test

      - name: Publicar Relatório de Testes
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: relatorio-testes
          path: |
            target/surefire-reports/
            target/screenshots/
```

## Integração com BrowserStack (Opcional)

Para rodar em dispositivos reais sem emulador local, use o BrowserStack via CI:

```yaml
- name: Executar testes no BrowserStack
  env:
    BROWSERSTACK_USERNAME: ${{ secrets.BROWSERSTACK_USERNAME }}
    BROWSERSTACK_ACCESS_KEY: ${{ secrets.BROWSERSTACK_ACCESS_KEY }}
  run: mvn test -Dplatform=browserstack
```

Configure os secrets em: **Settings → Secrets and variables → Actions**

## Configurando o app para CI

No `config.properties`, use caminhos relativos ao projeto:

```properties
android.app=${project.basedir}/src/test/resources/apps/meuapp.apk
appium.url=http://localhost:4723
```

## Relatório com Allure

O [Allure](https://docs.qameta.io/allure/) gera relatórios HTML bonitos e detalhados.

### Adicionar dependência no pom.xml

```xml
<dependency>
  <groupId>io.qameta.allure</groupId>
  <artifactId>allure-testng</artifactId>
  <version>2.24.0</version>
</dependency>
```

### Adicionar ao workflow

```yaml
- name: Gerar relatório Allure
  run: mvn allure:report
  if: always()

- name: Publicar relatório Allure
  uses: actions/upload-artifact@v4
  if: always()
  with:
    name: allure-report
    path: target/site/allure-maven-plugin/
```

## Executando apenas grupo "smoke" na PR

```yaml
- name: Executar Smoke Tests
  run: mvn test -Dgroups=smoke
```

## Boas Práticas

- Use `if: always()` nos steps de relatório para publicar mesmo quando os testes falham
- Armazene credenciais (BrowserStack, Sauce Labs) como **secrets** do GitHub — nunca no código
- Separe o job de smoke tests (rápido, em toda PR) do job de regressão completa (em merge para main)
- Configure o timeout do job para evitar testes presos por tempo indeterminado:

```yaml
jobs:
  testes-android:
    runs-on: ubuntu-latest
    timeout-minutes: 30
```

---

> Ir para: [Cloud Testing](3-Cloud-testing.md)
