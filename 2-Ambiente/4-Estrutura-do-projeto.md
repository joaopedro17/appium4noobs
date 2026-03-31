# Estrutura do Projeto

Uma boa organização de projeto facilita a manutenção e escalabilidade dos testes. Abaixo, uma estrutura recomendada para projetos Appium com Java e Maven.

## Estrutura Recomendada (Maven + TestNG)

```
meu-projeto-appium/
├── pom.xml
├── src/
│   └── test/
│       ├── java/
│       │   ├── base/
│       │   │   └── BaseTest.java          # Configuração base (driver, capabilities)
│       │   ├── pages/
│       │   │   ├── LoginPage.java         # Page Objects
│       │   │   └── HomePage.java
│       │   ├── tests/
│       │   │   ├── LoginTest.java         # Classes de teste
│       │   │   └── HomeTest.java
│       │   └── utils/
│       │       ├── DriverFactory.java     # Fábrica de drivers
│       │       └── WaitHelper.java        # Utilitários de espera
│       └── resources/
│           ├── apps/
│           │   └── meuapp.apk             # APK do app a ser testado
│           ├── config.properties          # Configurações (URL, device, etc.)
│           └── testng.xml                 # Suite de testes
```

## Arquivo `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.empresa</groupId>
  <artifactId>appium-tests</artifactId>
  <version>1.0.0</version>

  <dependencies>
    <!-- Appium Java Client -->
    <dependency>
      <groupId>io.appium</groupId>
      <artifactId>java-client</artifactId>
      <version>8.6.0</version>
    </dependency>

    <!-- TestNG -->
    <dependency>
      <groupId>org.testng</groupId>
      <artifactId>testng</artifactId>
      <version>7.8.0</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

## Arquivo `config.properties`

```properties
# Appium Server
appium.url=http://localhost:4723

# Android
android.platform=Android
android.version=13.0
android.device=emulator-5554
android.app=src/test/resources/apps/meuapp.apk
android.automation=UiAutomator2

# iOS
ios.platform=iOS
ios.version=16.0
ios.device=iPhone 14
ios.app=src/test/resources/apps/meuapp.app
ios.automation=XCUITest
```

## Arquivo `BaseTest.java`

```java
package base;

import io.appium.java_client.android.AndroidDriver;
import org.openqa.selenium.remote.DesiredCapabilities;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;
import java.net.URL;
import java.io.FileInputStream;
import java.util.Properties;

public class BaseTest {

    protected AndroidDriver driver;
    protected Properties config;

    @BeforeMethod
    public void setUp() throws Exception {
        config = new Properties();
        config.load(new FileInputStream("src/test/resources/config.properties"));

        DesiredCapabilities caps = new DesiredCapabilities();
        caps.setCapability("platformName", config.getProperty("android.platform"));
        caps.setCapability("appium:deviceName", config.getProperty("android.device"));
        caps.setCapability("appium:app", config.getProperty("android.app"));
        caps.setCapability("appium:automationName", config.getProperty("android.automation"));

        driver = new AndroidDriver(new URL(config.getProperty("appium.url")), caps);
    }

    @AfterMethod
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

## Arquivo `testng.xml`

```xml
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="Suite de Testes Mobile" parallel="classes" thread-count="2">
  <test name="Testes Android">
    <classes>
      <class name="tests.LoginTest"/>
      <class name="tests.HomeTest"/>
    </classes>
  </test>
</suite>
```

## Boas Práticas

- Separe sempre a **configuração do driver** (BaseTest) das **páginas** (Page Objects) e dos **testes**
- Use `config.properties` para evitar valores "hardcoded" no código
- Nomeie os arquivos de forma descritiva: `LoginPage`, `CheckoutTest`
- Coloque os APKs/IPAs na pasta `resources/apps/` e não no raiz do projeto

---

> Ir para: [Dicas Gerais](5-Dicas-gerais.md)
