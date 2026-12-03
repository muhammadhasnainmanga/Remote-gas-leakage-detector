# SafeKitchen monitor

The Pico W sends MQ-2 and HX711 readings to a FastAPI service on Azure App Service. The API stores readings in Neon Postgres, records alert emails in a durable outbox, and serves the dashboard.

## Current demo behavior

- MQ-2 is sampled and uploaded continuously by `Project2-source/newMQ2.py`; there is no fixed upload interval. An email is queued after **10 consecutive readings at or above raw ADC threshold 17000**. One alert is sent per high streak; a below-threshold reading rearms it. The raw threshold is not calibrated LPG ppm.
- Load-cell weight is averaged from three HX711 samples, rounded to the nearest 10 grams, and uploaded every **10 seconds**. Database values remain grams; the dashboard displays kilograms by default.
- The cylinder graph shows the latest reading in each chart interval instead of averaging readings in that interval.
- Estimated gas is `max(gross_weight - empty_cylinder_weight, 0)`. If empty-cylinder tare is unset, it defaults to 0. The dashboard shows a 10 kg scale, a 1 kg email threshold, last checked value/time, and cylinder-email count/last-send time. The graph plots estimated gas remaining.
- Both graphs can show the last 30 minutes, 1, 6, 12, or 24 hours, 7 days, or 30 days. Longer ranges group readings into wider time buckets. Average daily use is the first-to-latest weight decrease divided by elapsed hours, then multiplied by 24; the monthly estimate is the daily estimate multiplied by 30. These estimates do not account for refills.
- Low-gas email triggers when estimated gas falls below **1 kg**. It rearms only after weight rises to at least **1.2 kg**, which prevents noisy repeated emails around the threshold.
- The Pico sends each reading's value and device ID, plus a device timestamp when NTP is available. The API stores its own receive timestamp.
- Readings are sent immediately; if Wi-Fi or the API is unavailable, that sample is skipped. Sensor reads and HTTP requests run in the main loop.
- Email sends happen from a database-backed outbox worker, outside the reading request. Failed sends are retried with increasing delays; the dashboard counts successful sends.

## Neon setup

Run [`loadcell_schema.sql`](loadcell_schema.sql) in the Neon SQL editor before deployment. The API also creates and upgrades its operational tables on startup. The existing `mq2_readings` table must contain `value`, `device_id`, and `recorded_at` columns.

Empty-cylinder tare is configuration, separate from measurement history. It is stored server-side so the website and the email threshold use the same value. The website allows 0 kg until the tare is entered.

## API configuration

The prototype keeps its database URL and device token directly in `app.py`; the alert sender and recipients are constants in `email_alert.py`. SMTP server login is read from environment variables (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, and `SMTP_PASSWORD`). The Pico Wi-Fi settings are in `Project2-source/main.py`, while its API URL and token are in `Project2-source/newMQ2.py`.

## Pico setup

Copy `main.py` and `newMQ2.py` to the Pico W. Wi-Fi settings are directly in `main.py`; API URL and token are directly in `newMQ2.py`. `main.py` attempts NTP clock synchronization; if that fails, server receive timestamps remain available.

The Pico reads sensors and sends HTTP requests in the main loop.

The website shows the gas-leakage and cylinder-weight dashboards. The OLED and light controls, along with the animation picker, are not shown in the website. Legacy API routes remain for existing Pico firmware. The repository copy of the Pico program is in [`firmware/blink.py`](firmware/blink.py).

## API endpoints

- `POST /api/readings`: continuous MQ-2 readings. Payload includes `value`, `device_id`, and optional `device_time`.
- `POST /api/load-cell`: load-cell readings every 10 seconds, in grams. Payload includes `weight_grams`, `device_id`, and optional `device_time`.
- `GET /api/dashboard?period=hourly|daily|weekly&weight_period=hourly|daily|weekly`
- `GET/PUT /api/cylinder-settings`: read/update empty-cylinder tare in grams.
- `GET /api/animation`: legacy Pico display-state route; it returns the display mode and three text lines. The Neon `oled_animation_state` table must exist with its `id = 1` row.
- `PUT /api/display-text`: saves up to three 16-character lines for the OLED.
- `GET/POST /api/lights`: list or add a named light with its Pico GPIO pin.
- `PUT /api/lights/{id}`: set a light's saved `is_on` state. The Pico polls `/api/lights` and applies each state to its configured GPIO.
- `GET /health`: API health.
