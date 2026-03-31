# Primeiro Teste

Vamos criar um teste completo de login em um app Android. Vamos usar Java, TestNG e o padrão básico sem Page Object Model (para simplificar neste primeiro momento).

## Pré-requisitos

- Servidor Appium rodando: `appium`
- Emulador Android iniciado ou dispositivo conectado
- APK do app no caminho correto

## Estrutura do Projeto

```
primeiro-teste/
├── pom.xml
└── src/
    └── test/
        └── java/
            └── LoginTest.java
```

## pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.exemplo</groupId>
  <artifactId>primeiro-appium</artifactId>
  <version>1.0.0</version>

  <dependencies>
    <dependency>
      <groupId>io.appium</groupId>
      <artifactId>java-client</artifactId>
      <version>8.6.0</version>
    </dependency>
    <dependency>
      <groupId>org.testng</groupId>
      <artifactId>testng</artifactId>
      <version>7.8.0</version>
      <scope>test</scope>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>3.1.2</version>
      </plugin>
    </plugins>
  </build>
</project>
```

## LoginTest.java

```java
import io.appium.java_client.android.AndroidDriver;
import io.appium.java_client.android.options.UiAutomator2Options;
import org.openqa.selenium.By;
import org.openqa.selenium.WebElement;
import org.testng.Assert;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.Test;

import java.net.MalformedURLException;
import java.net.URL;
import java.time.Duration;

public class LoginTest {

    private AndroidDriver driver;

    @BeforeMethod
    public void setUp() throws MalformedURLException {
        UiAutomator2Options options = new UiAutomator2Options();
        options.setPlatformName("Android");
        options.setDeviceName("emulator-5554");
        options.setApp(System.getProperty("user.dir") + "/src/test/resources/apps/meuapp.apk");

        driver = new AndroidDriver(new URL("http://localhost:4723"), options);
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
    }

    @Test(description = "Login com credenciais válidas deve redirecionar para a Home")
    public void loginComSucesso() {
        // Encontra e preenche o campo de email
        WebElement campoEmail = driver.findElement(By.id("com.meuapp:id/campo_email"));
        campoEmail.sendKeys("usuario@email.com");

        // Encontra e preenche o campo de senha
        WebElement campoSenha = driver.findElement(By.id("com.meuapp:id/campo_senha"));
        campoSenha.sendKeys("senha123");

        // Clica no botão de login
        driver.findElement(By.id("com.meuapp:id/btn_entrar")).click();

        // Verifica se a tela Home foi exibida
        WebElement tituloPagina = driver.findElement(By.id("com.meuapp:id/titulo_home"));
        Assert.assertTrue(tituloPagina.isDisplayed(), "Tela Home não foi exibida após login");
        Assert.assertEquals(tituloPagina.getText(), "Início", "Texto do título incorreto");
    }

    @Test(description = "Login com senha errada deve exibir mensagem de erro")
    public void loginComSenhaErrada() {
        driver.findElement(By.id("com.meuapp:id/campo_email")).sendKeys("usuario@email.com");
        driver.findElement(By.id("com.meuapp:id/campo_senha")).sendKeys("senha_errada");
        driver.findElement(By.id("com.meuapp:id/btn_entrar")).click();

        WebElement msgErro = driver.findElement(By.id("com.meuapp:id/msg_erro"));
        Assert.assertTrue(msgErro.isDisplayed(), "Mensagem de erro não foi exibida");
        Assert.assertEquals(msgErro.getText(), "Email ou senha inválidos");
    }

    @AfterMethod
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
}
```

## Executando os Testes

### Via Maven

```bash
mvn test
```

### Via Maven com parâmetros

```bash
mvn test -Dtest=LoginTest#loginComSucesso
```

### Saída esperada

```
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## O que aconteceu?

1. `@BeforeMethod` — configura o driver Appium antes de cada teste
2. `@Test` — define o método como um teste e executa as ações
3. `@AfterMethod` — encerra o driver após cada teste (libera o dispositivo)

## Próximos Passos

Agora que seu primeiro teste funciona, vamos organizar melhor o código com **Page Object Model** no módulo Intermediário.

## Boas Práticas

- Sempre finalize o driver em `@AfterMethod` — evita processos "zumbis" no emulador
- Dê nomes descritivos aos testes (`loginComSucesso`, `loginComSenhaErrada`) — facilita o relatório
- Use `@BeforeMethod` e `@AfterMethod` do TestNG para isolar o estado entre testes

---

> Ir para: [Page Object Model](../4-Intermediario/1-Page-object.md)
