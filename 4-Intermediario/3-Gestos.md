# Gestos Avançados

Aplicativos mobile frequentemente exigem gestos complexos como swipe, pinch, drag & drop e scroll até um elemento. No Appium 2.x, a abordagem recomendada usa a API **W3C Actions**.

## Swipe

### Swipe para cima (rolar conteúdo)

```java
import org.openqa.selenium.interactions.PointerInput;
import org.openqa.selenium.interactions.Sequence;
import java.util.Arrays;
import java.time.Duration;

private void swipeUp(AndroidDriver driver) {
    Dimension size = driver.manage().window().getSize();
    int centerX = size.width / 2;
    int startY   = (int) (size.height * 0.80);
    int endY     = (int) (size.height * 0.20);

    PointerInput finger = new PointerInput(PointerInput.Kind.TOUCH, "finger");
    Sequence sequence = new Sequence(finger, 1)
        .addAction(finger.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(), centerX, startY))
        .addAction(finger.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(finger.createPointerMove(Duration.ofMillis(500), PointerInput.Origin.viewport(), centerX, endY))
        .addAction(finger.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));

    driver.perform(Arrays.asList(sequence));
}
```

### Swipe para esquerda (ex: deletar item ou navegar)

```java
private void swipeLeft(AndroidDriver driver, WebElement element) {
    Rectangle rect = element.getRect();
    int startX = rect.x + rect.width - 10;
    int endX   = rect.x + 10;
    int centerY = rect.y + rect.height / 2;

    PointerInput finger = new PointerInput(PointerInput.Kind.TOUCH, "finger");
    Sequence sequence = new Sequence(finger, 1)
        .addAction(finger.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(), startX, centerY))
        .addAction(finger.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(finger.createPointerMove(Duration.ofMillis(600), PointerInput.Origin.viewport(), endX, centerY))
        .addAction(finger.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));

    driver.perform(Arrays.asList(sequence));
}
```

## Scroll até um Elemento (Android — UIAutomator2)

A forma mais simples de rolar até um elemento no Android:

```java
import io.appium.java_client.AppiumBy;

// Rola até encontrar o texto "Configurações"
driver.findElement(AppiumBy.androidUIAutomator(
    "new UiScrollable(new UiSelector().scrollable(true))" +
    ".scrollIntoView(new UiSelector().text(\"Configurações\"))"
));
```

## Pinch (Zoom)

```java
private void pinchZoomIn(AndroidDriver driver) {
    Dimension size = driver.manage().window().getSize();
    int centerX = size.width / 2;
    int centerY = size.height / 2;

    // Dois dedos movendo para fora (zoom in)
    PointerInput finger1 = new PointerInput(PointerInput.Kind.TOUCH, "finger1");
    PointerInput finger2 = new PointerInput(PointerInput.Kind.TOUCH, "finger2");

    Sequence seq1 = new Sequence(finger1, 0)
        .addAction(finger1.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(), centerX, centerY - 50))
        .addAction(finger1.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(finger1.createPointerMove(Duration.ofMillis(600), PointerInput.Origin.viewport(), centerX, centerY - 200))
        .addAction(finger1.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));

    Sequence seq2 = new Sequence(finger2, 0)
        .addAction(finger2.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(), centerX, centerY + 50))
        .addAction(finger2.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(finger2.createPointerMove(Duration.ofMillis(600), PointerInput.Origin.viewport(), centerX, centerY + 200))
        .addAction(finger2.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));

    driver.perform(Arrays.asList(seq1, seq2));
}
```

## Drag and Drop

```java
private void dragAndDrop(AndroidDriver driver, WebElement origem, WebElement destino) {
    Point origemCenter  = origem.getRect().getPoint();
    Point destinoCenter = destino.getRect().getPoint();

    PointerInput finger = new PointerInput(PointerInput.Kind.TOUCH, "finger");
    Sequence sequence = new Sequence(finger, 1)
        .addAction(finger.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(),
            origemCenter.x, origemCenter.y))
        .addAction(finger.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        // Segura por 1 segundo antes de arrastar
        .addAction(finger.createPointerMove(Duration.ofSeconds(1), PointerInput.Origin.viewport(),
            origemCenter.x, origemCenter.y))
        .addAction(finger.createPointerMove(Duration.ofMillis(800), PointerInput.Origin.viewport(),
            destinoCenter.x, destinoCenter.y))
        .addAction(finger.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));

    driver.perform(Arrays.asList(sequence));
}
```

## Toque Duplo (Double Tap)

```java
private void doubleTap(AndroidDriver driver, WebElement element) {
    Point center = element.getRect().getPoint();

    PointerInput finger = new PointerInput(PointerInput.Kind.TOUCH, "finger");
    Sequence sequence = new Sequence(finger, 1)
        .addAction(finger.createPointerMove(Duration.ZERO, PointerInput.Origin.viewport(), center.x, center.y))
        .addAction(finger.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(finger.createPointerUp(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(new Pause(finger, Duration.ofMillis(100)))
        .addAction(finger.createPointerDown(PointerInput.MouseButton.LEFT.asArg()))
        .addAction(finger.createPointerUp(PointerInput.MouseButton.LEFT.asArg()));

    driver.perform(Arrays.asList(sequence));
}
```

## Boas Práticas

- Ajuste as durações (`Duration.ofMillis(...)`) conforme a velocidade de resposta do dispositivo
- Para Android, prefira `UIAutomator2` para scroll — é mais rápido e confiável que W3C Actions
- Crie métodos helper (`swipeUp`, `dragAndDrop`) em uma classe utilitária para reutilização
- Evite gestos baseados em coordenadas fixas — calcule sempre com base no tamanho real da tela

---

> Ir para: [Esperas e Sincronização](4-Esperas.md)
