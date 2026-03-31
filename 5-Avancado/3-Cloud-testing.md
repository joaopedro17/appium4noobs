# Cloud Testing

Executar testes em dispositivos reais na nuvem oferece cobertura muito maior do que um emulador local. Os principais provedores são **BrowserStack**, **Sauce Labs** e **LambdaTest**.

## Por que usar Cloud Testing?

| Emulador Local | Cloud Testing |
|----------------|---------------|
| Gratuito | Pago (mas com free tier) |
| Poucos dispositivos | Centenas de dispositivos reais |
| Sem acesso a iOS no Linux/Windows | iOS disponível em qualquer OS |
| Limitado para CI | Integração nativa com CI/CD |
| Precisa manter hardware | Sem manutenção |

## BrowserStack

O BrowserStack é um dos provedores mais populares e tem integração oficial com Appium.

### Configuração

Crie uma conta em [browserstack.com](https://www.browserstack.com/) e obtenha suas credenciais em **Account → Settings**.

### BrowserStackOptions.java

```java
package utils;

import io.appium.java_client.android.AndroidDriver;
import io.appium.java_client.android.options.UiAutomator2Options;
import java.net.MalformedURLException;
import java.net.URL;
import java.util.HashMap;

public class BrowserStackDriver {

    private static final String USERNAME    = System.getenv("BROWSERSTACK_USERNAME");
    private static final String ACCESS_KEY  = System.getenv("BROWSERSTACK_ACCESS_KEY");
    private static final String SERVER_URL  =
        "https://" + USERNAME + ":" + ACCESS_KEY + "@hub.browserstack.com/wd/hub";

    public static AndroidDriver criarDriver() throws MalformedURLException {
        UiAutomator2Options options = new UiAutomator2Options();

        // Dispositivo e plataforma
        options.setCapability("platformName", "android");
        options.setCapability("appium:deviceName", "Samsung Galaxy S23");
        options.setCapability("appium:platformVersion", "13.0");
        options.setCapability("appium:automationName", "UiAutomator2");

        // Upload do app: faça upload via BrowserStack App Upload API
        // e use o app_url retornado
        options.setCapability("appium:app", "bs://HASH_DO_APP");

        // Configurações do BrowserStack
        HashMap<String, Object> bsOptions = new HashMap<>();
        bsOptions.put("projectName", "Appium4Noobs");
        bsOptions.put("buildName", "Build-" + System.getenv("GITHUB_RUN_NUMBER"));
        bsOptions.put("sessionName", "Login Tests");
        bsOptions.put("networkLogs", true);
        bsOptions.put("deviceLogs", true);
        options.setCapability("bstack:options", bsOptions);

        return new AndroidDriver(new URL(SERVER_URL), options);
    }
}
```

### Upload do APK para BrowserStack

```bash
curl -u "SEU_USERNAME:SEU_ACCESS_KEY" \
  -X POST "https://api-cloud.browserstack.com/app-automate/upload" \
  -F "file=@/caminho/para/meuapp.apk"
```

A resposta contém o `app_url` (ex: `bs://abc123`) que você usa na capability `appium:app`.

## Sauce Labs

```java
import io.appium.java_client.android.AndroidDriver;
import io.appium.java_client.android.options.UiAutomator2Options;
import java.net.URL;
import java.util.HashMap;

public class SauceLabsDriver {

    private static final String USERNAME   = System.getenv("SAUCE_USERNAME");
    private static final String ACCESS_KEY = System.getenv("SAUCE_ACCESS_KEY");
    private static final String SERVER_URL =
        "https://" + USERNAME + ":" + ACCESS_KEY + "@ondemand.us-west-1.saucelabs.com:443/wd/hub";

    public static AndroidDriver criarDriver() throws Exception {
        UiAutomator2Options options = new UiAutomator2Options();
        options.setCapability("platformName", "Android");
        options.setCapability("appium:deviceName", "Google Pixel 7 Pro GoogleAPI Emulator");
        options.setCapability("appium:platformVersion", "13.0");
        options.setCapability("appium:automationName", "UiAutomator2");
        options.setCapability("appium:app", "storage:filename=meuapp.apk");

        HashMap<String, Object> sauceOptions = new HashMap<>();
        sauceOptions.put("build", "Appium4Noobs Build");
        sauceOptions.put("name", "Login Test");
        options.setCapability("sauce:options", sauceOptions);

        return new AndroidDriver(new URL(SERVER_URL), options);
    }
}
```

## LambdaTest

```java
public class LambdaTestDriver {

    private static final String USERNAME   = System.getenv("LT_USERNAME");
    private static final String ACCESS_KEY = System.getenv("LT_ACCESS_KEY");
    private static final String SERVER_URL =
        "https://" + USERNAME + ":" + ACCESS_KEY + "@mobile-hub.lambdatest.com/wd/hub";

    public static AndroidDriver criarDriver() throws Exception {
        UiAutomator2Options options = new UiAutomator2Options();
        options.setCapability("platformName", "Android");
        options.setCapability("appium:deviceName", "Pixel 6");
        options.setCapability("appium:platformVersion", "12");
        options.setCapability("appium:app", "lt://APP_ID");

        HashMap<String, Object> ltOptions = new HashMap<>();
        ltOptions.put("build", "Appium4Noobs Build");
        ltOptions.put("name", "Login Test");
        ltOptions.put("isRealMobile", true);
        options.setCapability("lt:options", ltOptions);

        return new AndroidDriver(new URL(SERVER_URL), options);
    }
}
```

## DriverFactory atualizado (local + cloud)

```java
public class DriverFactory {

    public static AppiumDriver create(String ambiente) throws Exception {
        return switch (ambiente.toLowerCase()) {
            case "local"         -> criarAndroidLocal();
            case "browserstack"  -> BrowserStackDriver.criarDriver();
            case "saucelabs"     -> SauceLabsDriver.criarDriver();
            default -> throw new IllegalArgumentException("Ambiente inválido: " + ambiente);
        };
    }
}
```

Execute com:

```bash
mvn test -Dambiente=browserstack
```

## Boas Práticas

- Armazene as credenciais de cloud como **variáveis de ambiente** (nunca no código ou no repositório)
- Faça upload do APK uma vez e reutilize o hash em múltiplos testes para economizar tempo
- Use os dashboards de cloud testing para analisar falhas com vídeo e logs do dispositivo
- Combine: **emulador local** durante o desenvolvimento e **dispositivos reais na cloud** no CI/CD

---

> Ir para: [Appium Inspector](4-Appium-inspector.md)
