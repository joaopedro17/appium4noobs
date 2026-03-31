# Dicas Gerais

## Appium Inspector

O **Appium Inspector** é uma ferramenta visual que permite inspecionar a hierarquia de elementos de um app em execução no emulador/dispositivo. É essencial para descobrir os IDs, XPaths e outros atributos dos elementos.

### Instalação

Baixe o instalador para seu sistema operacional em:
[github.com/appium/appium-inspector/releases](https://github.com/appium/appium-inspector/releases)

### Como usar

1. Inicie o servidor Appium: `appium`
2. Abra o Appium Inspector
3. Preencha as **Desired Capabilities** com as informações do seu dispositivo e app
4. Clique em **Start Session**
5. Clique nos elementos para ver seus atributos (resource-id, text, accessibility-id, etc.)

### Exemplo de Capabilities no Inspector (Android)

```json
{
  "platformName": "Android",
  "appium:deviceName": "emulator-5554",
  "appium:app": "/caminho/para/meuapp.apk",
  "appium:automationName": "UiAutomator2"
}
```

## Appium Doctor

Sempre que tiver problemas com o ambiente, execute:

```bash
appium-doctor --android
# ou
appium-doctor --ios
```

Ele vai mostrar o que está OK (✔) e o que precisa ser corrigido (✖).

## Dicas de Produtividade

### Iniciar o servidor Appium em background

```bash
appium &
```

### Verificar se o servidor está rodando

```bash
curl http://localhost:4723/status
```

Resposta esperada:

```json
{"value": {"ready": true, "message": "The server is ready to accept new connections", ...}}
```

### Listar dispositivos conectados (Android)

```bash
adb devices
```

### Instalar um APK via ADB

```bash
adb install caminho/para/meuapp.apk
```

### Capturar logs do dispositivo

```bash
adb logcat
```

## Extensão para IDEs

### IntelliJ IDEA / Android Studio

- Use o plugin **Appium** para autocomplete e suporte ao Java Client
- Configure o **TestNG** ou **JUnit** como runner de testes

### VS Code (para JavaScript/TypeScript)

- Instale a extensão **WebdriverIO** para suporte ao protocolo WebDriver
- Use `npm init wdio@latest` para projetos com WebdriverIO + Appium

## Boas Práticas

- Nunca deixe o servidor Appium rodando em segundo plano sem necessidade — isso consome recursos
- Use o Appium Inspector para mapear elementos antes de escrever os testes
- Prefira `accessibility-id` e `resource-id` a XPath sempre que possível (mais rápido e resiliente)

---

> Ir para: [Seletores](../3-Basico/1-Seletores.md)
