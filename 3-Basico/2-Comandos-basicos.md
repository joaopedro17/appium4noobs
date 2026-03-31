# Comandos Básicos

O Appium Java Client oferece uma série de comandos para interagir com elementos e o dispositivo. Veja os mais utilizados:

## Gerenciamento do App

```java
// Iniciar o app (definido nas capabilities)
driver.activateApp("com.meuapp.android");

// Fechar o app sem encerrar a sessão
driver.terminateApp("com.meuapp.android");

// Instalar um app
driver.installApp("/caminho/para/meuapp.apk");

// Verificar se o app está instalado
boolean instalado = driver.isAppInstalled("com.meuapp.android");

// Remover o app
driver.removeApp("com.meuapp.android");

// Colocar o app em background por 3 segundos
driver.runAppInBackground(Duration.ofSeconds(3));
```

## Cliques e Toques

```java
// Clicar em um elemento
driver.findElement(By.id("com.app:id/btn_entrar")).click();

// Clicar em coordenadas absolutas (evite quando possível)
new Actions(driver).moveToLocation(250, 500).click().perform();

// Toque longo (long press)
WebElement elemento = driver.findElement(By.id("com.app:id/item_lista"));
new Actions(driver)
    .clickAndHold(elemento)
    .pause(Duration.ofSeconds(2))
    .release()
    .perform();
```

## Entrada de Texto

```java
WebElement campo = driver.findElement(By.id("com.app:id/campo_email"));

// Digitar texto
campo.sendKeys("usuario@email.com");

// Limpar o campo
campo.clear();

// Limpar e digitar
campo.clear();
campo.sendKeys("novo@email.com");
```

## Leitura de Atributos

```java
WebElement elemento = driver.findElement(By.id("com.app:id/texto_status"));

// Obter o texto visível
String texto = elemento.getText();

// Verificar se está visível
boolean visivel = elemento.isDisplayed();

// Verificar se está habilitado
boolean habilitado = elemento.isEnabled();

// Obter um atributo específico
String valor = elemento.getAttribute("content-desc");
String resourceId = elemento.getAttribute("resource-id");
```

## Rolagem e Swipe

```java
import io.appium.java_client.android.AndroidDriver;
import org.openqa.selenium.interactions.PointerInput;
import org.openqa.selenium.interactions.Sequence;
import java.util.Arrays;

// Swipe de baixo para cima (rolar para cima)
private void swipeUp(AndroidDriver driver) {
    Dimension size = driver.manage().window().getSize();
    int startX = size.width / 2;
    int startY = (int) (size.height * 0.8);
    int endY   = (int) (size.height * 0.2);

    PointerInput finger = new PointerInput(PointerInput.Kind.TOUCH, "finger");
    Sequence swipe = new Sequence(finger, 1)
        .addAction(finger.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(), startX, startY))
        .addAction(finger.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(finger.createPointerMove(Duration.ofMillis(600), PointerInput.Origin.viewport(), startX, endY))
        .addAction(finger.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));

    driver.perform(Arrays.asList(swipe));
}
```

## Navegação

```java
// Pressionar o botão voltar do Android
driver.navigate().back();

// Pressionar o botão home do Android
((AndroidDriver) driver).pressKey(new KeyEvent(AndroidKey.HOME));

// Girar a tela para paisagem
driver.rotate(ScreenOrientation.LANDSCAPE);

// Voltar para retrato
driver.rotate(ScreenOrientation.PORTRAIT);
```

## Screenshots

```java
import org.openqa.selenium.OutputType;
import java.io.File;
import org.apache.commons.io.FileUtils;

// Tirar screenshot
File screenshot = driver.getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(screenshot, new File("screenshot.png"));
```

## Contextos (para apps híbridos)

```java
// Listar todos os contextos disponíveis
Set<String> contextos = driver.getContextHandles();
// Ex: [NATIVE_APP, WEBVIEW_com.meuapp]

// Mudar para WebView
driver.context("WEBVIEW_com.meuapp");

// Voltar para nativo
driver.context("NATIVE_APP");
```

## Boas Práticas

- Use `isDisplayed()` antes de interagir com elementos para evitar exceções
- Prefira `sendKeys()` a `clear()` + `sendKeys()` separados — menos chamadas ao servidor
- Evite coordenadas absolutas: quebre em dispositivos com tamanhos de tela diferentes
- Para rolagem, prefira `UIAutomator2` no Android (mais rápido que W3C Actions)

---

> Ir para: [Assertions](3-Assertions.md)
