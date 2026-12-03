# Crypto Price Notifier

Bot de Telegram que vigila precios en CoinGecko y te avisa cuando cruzan un umbral.

## Tenerlo corriendo en 5 minutos

### 1. Clona el repo

```bash
git clone https://github.com/RanuK12/crypto-price-notifier.git
cd crypto-price-notifier
```

### 2. Crea tu config.yaml

Copia el ejemplo y edítalo con tus datos:

```bash
cp config.example.yaml config.yaml
```

Edita `config.yaml` con:
- `telegram.token`: el token de tu bot (consigue uno con [@BotFather](https://t.me/BotFather) → `/newbot`)
- `telegram.chat_id`: el ID del chat donde recibirás avisos (consíguelo con [@userinfobot](https://t.me/userinfobot))
- `price.coin_id`: la moneda en CoinGecko (ej. `bitcoin`, `ethereum`, `dogecoin`)
- `price.threshold_usd`: el precio umbral
- `price.direction`: `"above"` o `"below"`

### 3. Correlo con Docker (una línea)

```bash
docker run -d --name crypto-notifier \
  -v "$(pwd)/config.yaml:/app/config.yaml" \
  ranuk/crypto-price-notifier
```

Si no tienes la imagen, búla primero:

```bash
docker build -t ranuk/crypto-price-notifier .
```

### 4. Errores comunes y cómo arreglarlos

| Error | Qué falta | Cómo arreglar |
|-------|-----------|---------------|
| `ERROR: No se encontró config.yaml.` | No existe el archivo de configuración | Ejecuta `cp config.example.yaml config.yaml` y edítalo con tus datos |
| `ERROR: Falta el token de Telegram en config.yaml.` | El token no está puesto | Obtén un token con [@BotFather](https://t.me/BotFather) y ponlo en `telegram.token` |
| `telegram.error.InvalidToken` | El token es inválido | Verificá que copiaste bien el token de @BotFather |
| `400 Bad Request: chat not found` | El chat_id es incorrecto | Enviá un mensaje a tu bot primero y confirmá el chat_id con @userinfobot |

### Variables de entorno alternativas

Si preferís no usar `config.yaml`, podés pasar los valores por variables de entorno:

```bash
docker run -d \
  -e TELEGRAM_TOKEN=tu_token \
  -e TELEGRAM_CHAT_ID=123456789 \
  -e COIN_ID=bitcoin \
  -e THRESHOLD_USD=30000 \
  -e DIRECTION=above \
  ranuk/crypto-price-notifier
```

## Desarrollo

```bash
pip install -r requirements.txt
python main.py
```
