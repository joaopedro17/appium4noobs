# Seletores

Para interagir com elementos de um app, o Appium precisa primeiro localizá-los na tela. Existem várias estratégias de seleção — cada uma com seus prós e contras.

## Estratégias de Localização

### 1. ID (resource-id) — Recomendado para Android

O atributo `resource-id` é o identificador único de um elemento no Android. É a estratégia mais rápida e confiável.

```java
driver.findElement(By.id("com.meuapp:id/btn_login")).click();
```

No Appium Inspector, você verá algo como `resource-id: com.meuapp:id/btn_login`.

### 2. Accessibility ID — Recomendado para iOS e Android

O `accessibility-id` funciona em ambas as plataformas e é a forma mais portátil de localizar elementos.

```java
driver.findElement(AppiumBy.accessibilityId("Botão de Login")).click();
```

No Android, corresponde ao atributo `content-desc`. No iOS, ao `accessibilityIdentifier`.

### 3. XPath

XPath é poderoso, mas mais lento. Use apenas quando outras estratégias não forem viáveis.

```java
// Por texto exato
driver.findElement(By.xpath("//android.widget.Button[@text='Entrar']")).click();

// Por atributo parcial (contains)
driver.findElement(By.xpath("//*[contains(@text,'Bem-vindo')]"));

// Hierarquia
driver.findElement(By.xpath("//android.widget.LinearLayout/android.widget.TextView[1]"));
```

### 4. Class Name

Localiza elementos pelo nome da classe do componente.

```java
// Pega o primeiro campo de texto da tela
driver.findElement(By.className("android.widget.EditText")).sendKeys("texto");
```

### 5. UIAutomator2 (Android)

O driver UiAutomator2 permite consultas poderosas usando a API nativa do Android:

```java
import io.appium.java_client.AppiumBy;

// Por texto
driver.findElement(AppiumBy.androidUIAutomator(
    "new UiSelector().text(\"Entrar\")"
)).click();

// Por descrição
driver.findElement(AppiumBy.androidUIAutomator(
    "new UiSelector().description(\"campo_email\")"
));

// Rolagem até encontrar o elemento
driver.findElement(AppiumBy.androidUIAutomator(
    "new UiScrollable(new UiSelector().scrollable(true))" +
    ".scrollIntoView(new UiSelector().text(\"Item no Fundo\"))"
));
```

### 6. iOS Predicate String (iOS)

Para iOS, é possível usar predicados NSPredicate:

```java
driver.findElement(AppiumBy.iOSNsPredicateString(
    "label == 'Entrar' AND type == 'XCUIElementTypeButton'"
)).click();
```

### 7. iOS Class Chain (iOS)

Uma alternativa mais performática que XPath para iOS:

```java
driver.findElement(AppiumBy.iOSClassChain(
    "**/XCUIElementTypeButton[`label == 'Entrar'`]"
)).click();
```

## Comparativo de Estratégias

| Estratégia | Android | iOS | Performance | Fragilidade |
|------------|---------|-----|-------------|-------------|
| ID (resource-id) | ✅ | ❌ | Alta | Baixa |
| Accessibility ID | ✅ | ✅ | Alta | Baixa |
| XPath | ✅ | ✅ | Baixa | Alta |
| Class Name | ✅ | ✅ | Média | Média |
| UIAutomator2 | ✅ | ❌ | Alta | Baixa |
| iOS Predicate | ❌ | ✅ | Alta | Baixa |
| iOS Class Chain | ❌ | ✅ | Alta | Baixa |

## Localizar Múltiplos Elementos

```java
// Retorna uma lista de elementos
List<WebElement> botoes = driver.findElements(
    By.className("android.widget.Button")
);

for (WebElement botao : botoes) {
    System.out.println(botao.getText());
}
```

## Boas Práticas

- Prefira **Accessibility ID** para testes cross-platform (Android + iOS)
- Use **resource-id** para Android quando precisar de máxima performance
- Evite XPath baseado em índice (`[1]`, `[2]`) — quebre facilmente com mudanças de layout
- Peça para o time de desenvolvimento adicionar `content-desc` (Android) e `accessibilityIdentifier` (iOS) nos elementos importantes

---

> Ir para: [Comandos Básicos](2-Comandos-basicos.md)
