# Page Object Model

O **Page Object Model (POM)** é um padrão de design que organiza o código de testes separando a **lógica de navegação e localização de elementos** da **lógica dos testes em si**. Cada tela do app é representada por uma classe Java.

## Por que usar POM?

| Sem POM | Com POM |
|---------|---------|
| IDs duplicados em vários testes | IDs centralizados em um só lugar |
| Mudança de ID = atualização em N arquivos | Mudança de ID = atualização em 1 arquivo |
| Testes difíceis de ler | Testes legíveis como especificação |
| Código duplicado | Reutilização de código |

## Estrutura

```
src/test/java/
├── base/
│   └── BaseTest.java
├── pages/
│   ├── LoginPage.java
│   └── HomePage.java
└── tests/
    └── LoginTest.java
```

## BaseTest.java

```java
package base;

import io.appium.java_client.android.AndroidDriver;
import io.appium.java_client.android.options.UiAutomator2Options;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;

import java.net.MalformedURLException;
import java.net.URL;
import java.time.Duration;

public class BaseTest {

    protected AndroidDriver driver;

    @BeforeMethod
    public void setUp() throws MalformedURLException {
        UiAutomator2Options options = new UiAutomator2Options();
        options.setPlatformName("Android");
        options.setDeviceName("emulator-5554");
        options.setApp(System.getProperty("user.dir") + "/src/test/resources/apps/meuapp.apk");

        driver = new AndroidDriver(new URL("http://localhost:4723"), options);
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
    }

    @AfterMethod
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

## LoginPage.java

```java
package pages;

import io.appium.java_client.android.AndroidDriver;
import org.openqa.selenium.By;

public class LoginPage {

    private final AndroidDriver driver;

    // Seletores da tela de Login
    private final By campoEmail  = By.id("com.meuapp:id/campo_email");
    private final By campoSenha  = By.id("com.meuapp:id/campo_senha");
    private final By btnEntrar   = By.id("com.meuapp:id/btn_entrar");
    private final By msgErro     = By.id("com.meuapp:id/msg_erro");

    public LoginPage(AndroidDriver driver) {
        this.driver = driver;
    }

    public LoginPage preencherEmail(String email) {
        driver.findElement(campoEmail).sendKeys(email);
        return this;
    }

    public LoginPage preencherSenha(String senha) {
        driver.findElement(campoSenha).sendKeys(senha);
        return this;
    }

    public HomePage clicarEntrar() {
        driver.findElement(btnEntrar).click();
        return new HomePage(driver);
    }

    public String obterMensagemErro() {
        return driver.findElement(msgErro).getText();
    }

    public boolean erroEstaVisivel() {
        return driver.findElement(msgErro).isDisplayed();
    }
}
```

## HomePage.java

```java
package pages;

import io.appium.java_client.android.AndroidDriver;
import org.openqa.selenium.By;

public class HomePage {

    private final AndroidDriver driver;

    private final By tituloHome = By.id("com.meuapp:id/titulo_home");

    public HomePage(AndroidDriver driver) {
        this.driver = driver;
    }

    public boolean estaVisivel() {
        return driver.findElement(tituloHome).isDisplayed();
    }

    public String obterTitulo() {
        return driver.findElement(tituloHome).getText();
    }
}
```

## LoginTest.java (com POM)

```java
package tests;

import base.BaseTest;
import pages.HomePage;
import pages.LoginPage;
import org.testng.Assert;
import org.testng.annotations.Test;

public class LoginTest extends BaseTest {

    @Test(description = "Login com credenciais válidas deve ir para Home")
    public void loginComSucesso() {
        HomePage home = new LoginPage(driver)
            .preencherEmail("usuario@email.com")
            .preencherSenha("senha123")
            .clicarEntrar();

        Assert.assertTrue(home.estaVisivel(), "Tela Home não apareceu");
        Assert.assertEquals(home.obterTitulo(), "Início");
    }

    @Test(description = "Login com senha errada deve exibir mensagem de erro")
    public void loginComSenhaErrada() {
        LoginPage loginPage = new LoginPage(driver)
            .preencherEmail("usuario@email.com")
            .preencherSenha("senha_errada");

        loginPage.clicarEntrar();

        Assert.assertTrue(loginPage.erroEstaVisivel());
        Assert.assertEquals(loginPage.obterMensagemErro(), "Email ou senha inválidos");
    }
}
```

Perceba como o teste ficou **muito mais legível**! Ele descreve o comportamento esperado em termos de negócio, sem detalhes de implementação.

## Boas Práticas

- Use **method chaining** (retornar `this` ou a próxima page) para fluentez
- Não coloque assertions dentro das Page Objects — elas devem apenas **navegar e retornar dados**
- Nomeie os métodos da Page Object de forma descritiva: `preencherEmail`, `clicarEntrar`
- Crie uma classe de Page Object para **cada tela** do app

---

> Ir para: [Desired Capabilities](2-Capabilities.md)
