# Assertions

As **assertions** (asserções) são verificações que confirmam se o comportamento do app está correto. Se uma asserção falhar, o teste falha e informa o problema encontrado.

No ecossistema Java, as bibliotecas mais usadas são **TestNG Assertions** e **AssertJ**.

## TestNG Assertions

```java
import org.testng.Assert;

// Verificar se um valor é verdadeiro
Assert.assertTrue(elemento.isDisplayed(), "O elemento deveria estar visível");

// Verificar se um valor é falso
Assert.assertFalse(botao.isEnabled(), "O botão deveria estar desabilitado");

// Verificar igualdade
Assert.assertEquals(elemento.getText(), "Bem-vindo!", "Texto incorreto");

// Verificar se é nulo
Assert.assertNull(valor);
Assert.assertNotNull(driver.findElement(By.id("com.app:id/titulo")));
```

## AssertJ (mais expressivo)

```java
import static org.assertj.core.api.Assertions.assertThat;

WebElement titulo = driver.findElement(By.id("com.app:id/titulo"));

// Verificar texto
assertThat(titulo.getText()).isEqualTo("Bem-vindo!");

// Verificar se contém texto
assertThat(titulo.getText()).contains("vindo");

// Verificar visibilidade
assertThat(titulo.isDisplayed()).isTrue();

// Verificar lista
List<WebElement> itens = driver.findElements(By.className("android.widget.TextView"));
assertThat(itens).hasSize(5);
assertThat(itens).isNotEmpty();
```

## Verificações Comuns

### Elemento está visível

```java
WebElement elemento = driver.findElement(By.id("com.app:id/mensagem_sucesso"));
Assert.assertTrue(elemento.isDisplayed(), "Mensagem de sucesso não apareceu");
```

### Texto correto

```java
String textoAtual = driver.findElement(By.id("com.app:id/saldo")).getText();
Assert.assertEquals(textoAtual, "R$ 1.000,00", "Saldo incorreto");
```

### Elemento não existe na tela

```java
List<WebElement> erros = driver.findElements(By.id("com.app:id/msg_erro"));
Assert.assertTrue(erros.isEmpty(), "Não deveria exibir mensagem de erro");
```

### Verificar atributo

```java
WebElement checkbox = driver.findElement(By.id("com.app:id/checkbox_termos"));
String marcado = checkbox.getAttribute("checked");
Assert.assertEquals(marcado, "true", "Checkbox deveria estar marcado");
```

### Verificar URL atual (apps híbridos)

```java
driver.context("WEBVIEW_com.meuapp");
String url = driver.getCurrentUrl();
assertThat(url).contains("meusite.com/dashboard");
```

## Soft Assertions (AssertJ)

Soft assertions acumulam todas as falhas antes de reportar, em vez de parar no primeiro erro:

```java
import org.assertj.core.api.SoftAssertions;

SoftAssertions soft = new SoftAssertions();

soft.assertThat(tituloTela.getText()).isEqualTo("Home");
soft.assertThat(btnPerfil.isDisplayed()).isTrue();
soft.assertThat(contador.getText()).isEqualTo("3 notificações");

soft.assertAll(); // lança exceção com todos os erros acumulados
```

## Boas Práticas

- Sempre inclua uma **mensagem descritiva** nas asserções — facilita o diagnóstico quando o teste falha
- Use **soft assertions** quando quiser verificar múltiplos campos de uma vez sem parar no primeiro erro
- Prefira verificar **estado observável** (texto, visibilidade) a verificar internals do app
- Adicione asserções ao final de cada ação importante para validar o resultado esperado

---

> Ir para: [Primeiro Teste](4-Primeiro-teste.md)
