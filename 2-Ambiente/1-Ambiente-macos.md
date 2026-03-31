# Configuração no macOS

## Pré-requisitos

- macOS 12 (Monterey) ou superior
- Xcode instalado (para testes iOS)
- Android Studio instalado (para testes Android)
- Node.js 16+ instalado
- Java JDK 11+

## 1. Instalar o Node.js

Se ainda não tiver o Node.js, instale via [Homebrew](https://brew.sh/):

```bash
brew install node
```

Verifique a instalação:

```bash
node --version
npm --version
```

## 2. Instalar o Appium 2.x

```bash
npm install -g appium
```

Verifique:

```bash
appium --version
```

## 3. Instalar os Drivers

### Driver para Android (UiAutomator2)

```bash
appium driver install uiautomator2
```

### Driver para iOS (XCUITest)

```bash
appium driver install xcuitest
```

Liste os drivers instalados:

```bash
appium driver list --installed
```

## 4. Configuração para Android

### Instalar o Android Studio

Baixe o [Android Studio](https://developer.android.com/studio) e instale. Ele inclui o SDK e o emulador.

### Configurar variáveis de ambiente

Adicione ao seu `~/.zshrc` ou `~/.bash_profile`:

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Recarregue:

```bash
source ~/.zshrc
```

### Verificar ADB

```bash
adb devices
```

Inicie um emulador Android pelo Android Studio. O comando deve listar o dispositivo.

## 5. Configuração para iOS

### Instalar o Xcode

Instale o **Xcode** pela App Store ou pelo [site oficial](https://developer.apple.com/xcode/).

### Instalar Command Line Tools

```bash
xcode-select --install
```

### Instalar dependências adicionais

```bash
brew install carthage
npm install -g ios-deploy
```

### Abrir o Simulador iOS

```bash
open -a Simulator
```

## 6. Verificar o ambiente com appium-doctor

O `appium-doctor` verifica se tudo está configurado corretamente:

```bash
npm install -g @appium/doctor
appium-doctor --android
appium-doctor --ios
```

Resolva quaisquer problemas apontados antes de continuar.

## 7. Iniciar o Servidor Appium

```bash
appium
```

Você deve ver:

```
[Appium] Welcome to Appium v2.x.x
[Appium] Appium REST http interface listener started on 0.0.0.0:4723
```

## Boas Práticas

- Mantenha o Android SDK e Xcode sempre atualizados
- Use o `appium-doctor` sempre que atualizar o Appium ou o SDK
- Configure as variáveis de ambiente em `.zshrc` para persistirem entre sessões

---

> Ir para: [Configuração no Windows](2-Ambiente-windows.md)
