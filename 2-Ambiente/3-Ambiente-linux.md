# Configuração no Linux

## Pré-requisitos

- Ubuntu 20.04+ ou distribuição equivalente
- Android Studio instalado
- Node.js 16+ instalado
- Java JDK 11+

> **Nota:** Testes iOS **não são suportados** no Linux. Para isso, é necessário usar macOS.

## 1. Instalar o Node.js

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Verifique:

```bash
node --version
npm --version
```

## 2. Instalar o Java JDK

```bash
sudo apt update
sudo apt install openjdk-11-jdk -y
```

Configure `JAVA_HOME` no `~/.bashrc`:

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export PATH=$PATH:$JAVA_HOME/bin
```

Recarregue:

```bash
source ~/.bashrc
java -version
```

## 3. Instalar o Appium 2.x

```bash
npm install -g appium
appium --version
```

## 4. Instalar o Driver Android (UiAutomator2)

```bash
appium driver install uiautomator2
```

## 5. Configurar o Android Studio

### Instalar o Android Studio

Baixe o [Android Studio](https://developer.android.com/studio) e extraia:

```bash
tar -xzf android-studio-*.tar.gz -C ~/
~/android-studio/bin/studio.sh
```

### Configurar variáveis de ambiente

Adicione ao `~/.bashrc`:

```bash
export ANDROID_HOME=$HOME/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/tools
export PATH=$PATH:$ANDROID_HOME/tools/bin
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Recarregue:

```bash
source ~/.bashrc
```

### Verificar ADB

```bash
adb devices
```

## 6. Verificar o ambiente com appium-doctor

```bash
npm install -g @appium/doctor
appium-doctor --android
```

## 7. Iniciar o Servidor Appium

```bash
appium
```

## Boas Práticas

- No Linux, emuladores Android podem precisar de aceleração KVM:

```bash
sudo apt install -y qemu-kvm
sudo adduser $USER kvm
```

- Reinicie a sessão após adicionar o usuário ao grupo `kvm`

---

> Ir para: [Estrutura do Projeto](4-Estrutura-do-projeto.md)
