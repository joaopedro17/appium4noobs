# Configuração no Windows

## Pré-requisitos

- Windows 10 ou superior
- Android Studio instalado
- Node.js 16+ instalado
- Java JDK 11+

> **Nota:** Testes iOS **não são suportados** no Windows. Para isso, é necessário usar macOS.

## 1. Instalar o Node.js

Baixe o instalador em [nodejs.org](https://nodejs.org/) e siga os passos. Escolha a versão LTS.

Verifique:

```cmd
node --version
npm --version
```

## 2. Instalar o Java JDK

Baixe o JDK 11 ou superior do [site da Oracle](https://www.oracle.com/java/technologies/downloads/) ou use o [Eclipse Temurin](https://adoptium.net/).

Configure a variável de ambiente `JAVA_HOME`:

1. Clique em **Iniciar** → pesquise por "Variáveis de Ambiente" → clique em **Editar as variáveis de ambiente do sistema**
2. Em **Variáveis do Sistema**, clique em **Novo**
3. Nome: `JAVA_HOME` | Valor: `C:\Program Files\Eclipse Adoptium\jdk-11.x.x.x-hotspot` (ajuste para o seu caminho)
4. Adicione `%JAVA_HOME%\bin` à variável `Path`

Verifique:

```cmd
java -version
```

## 3. Instalar o Appium 2.x

Abra o **Prompt de Comando** ou **PowerShell** como administrador:

```cmd
npm install -g appium
```

Verifique:

```cmd
appium --version
```

## 4. Instalar o Driver Android (UiAutomator2)

```cmd
appium driver install uiautomator2
```

## 5. Configurar o Android Studio

### Instalar o Android Studio

Baixe o [Android Studio](https://developer.android.com/studio) e instale.

### Configurar variáveis de ambiente

1. Configure `ANDROID_HOME`:
   - Nome: `ANDROID_HOME` | Valor: `C:\Users\SeuUsuario\AppData\Local\Android\Sdk`
2. Adicione ao `Path`:
   - `%ANDROID_HOME%\platform-tools`
   - `%ANDROID_HOME%\tools`
   - `%ANDROID_HOME%\tools\bin`
   - `%ANDROID_HOME%\emulator`

### Verificar ADB

```cmd
adb devices
```

Inicie um emulador pelo Android Studio e execute o comando novamente.

## 6. Verificar o ambiente com appium-doctor

```cmd
npm install -g @appium/doctor
appium-doctor --android
```

Resolva qualquer problema apontado antes de continuar.

## 7. Iniciar o Servidor Appium

```cmd
appium
```

## Boas Práticas

- Execute o Prompt de Comando como **Administrador** ao instalar pacotes globais com npm
- Configure as variáveis de ambiente pelo painel do sistema para que persistam
- Use o **Android Emulator** do Android Studio para testes locais

---

> Ir para: [Configuração no Linux](3-Ambiente-linux.md)
