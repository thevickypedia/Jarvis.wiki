Environment variables are loaded from a `.env` file and validated using `pydantic`

> All environment variables are optional and _almost all_ of them are feature specific<br>
> Jarvis supports custom filename for `.env` file source.<br>
> All environment variables are case insensitive.

<details>
<summary><strong>How to use a custom filename for environment variables?</strong></summary>

Jarvis can use any file as source for environment variables, provided that the filename is set as an env var before importing `jarvis`

**Example**

```python
import os

os.environ['env_file'] = "custom.txt"

import jarvis

if __name__ == '__main__':
    jarvis.start()
```
</details>

### Primary
- **ROOT_PASSWORD** - System password to get the system vitals and run other `sudo` commands. (_mandatory for `Linux`_)
- **NAME** - Name which Jarvis should address the user by. Defaults to `Vignesh`
- **TITLE** - Title which Jarvis should address the user by. Defaults to `sir`
- **BIRTHDAY** - Birth date in the format DD-MM - Example: `24-April`
- **LIMITED** - Boolean flag to run only the main version of `Jarvis` skipping background processes. Defaults to `False` (_enforced based on the number of CPU cores_)
- **PLOT_MIC** - Boolean value to show microphone usage in realtime. Defaults to `True`

---

### Peripherals
- **CAMERA_INDEX** - Camera index that has to be used. Run [camera.py](https://github.com/thevickypedia/Jarvis/tree/master/jarvis/modules/camera/camera.py) to get the index value of each camera.
- **SPEAKER_INDEX** - Speaker index that has to be used. Run [peripherals.py](https://github.com/thevickypedia/Jarvis/tree/master/jarvis/modules/peripherals.py) to get the index value of each speaker.
- **MICROPHONE_INDEX** - Microphone index that has to be used. Run [peripherals.py](https://github.com/thevickypedia/Jarvis/tree/master/jarvis/modules/peripherals.py) to get the index value of each microphone.

---

### Audio
- **WAKE_WORDS** - List of wake words to initiate Jarvis. Defaults to `['jarvis']` (Defaults to `['alexa']` in legacy macOS)<br>
:warning: Jarvis has limitations on the wake words as it relies on ML libraries for wake word detection.

- **VOICE_NAME** - Name of the voice supported by the OperatingSystem. Defaults to the author's favorite.
- **SPEECH_RATE** - Speed/rate at which the text should be spoken. Defaults to the value from `pyttsx3` module. Typically `200`

    <details>
    <summary><strong><i>To add more voices</i></strong></summary>

    **macOS**:
    >   - System Preferences → Accessibility → Spoken Content → System voice → Manage Voices...

    **Windows**:
    >   - Settings → Time & Language → Speech → Manage voices → Add voices

    </details>

- **SENSITIVITY** - Hot word detection sensitivity. Allowed range: [0-1] Defaults to `0.5`
- **LISTENER_TIMEOUT** - Timeout in seconds until which the listener should wait for speech. Defaults to `3`
- **LISTENER_PHRASE_LIMIT** - Timeout in seconds until which the listener will remain active. Defaults to `None`
- **RECOGNIZER_CONFIDENCE** - Confidence level to check before prompting for a confirmation. Defaults to `0` _(no confirmation)_
- **RECOGNIZER_SETTINGS** - A JSON object with customized speech recognition settings.

    <details>
    <summary><strong><i>Custom settings for speech recognition</i></strong></summary>

    These are customized according to the author's voice pitch.
    Please use [recognizer.py](https://github.com/thevickypedia/Jarvis/blob/master/jarvis/modules/microphone/recognizer.py) to figure out the suitable values on a trial and error basis.

    Sample settings (formatted as JSON object)
    <br>
    `RECOGNIZER_SETTINGS`: `'{"energy_threshold": 1100, "dynamic_energy_threshold": false, "pause_threshold": 2, "phrase_threshold": 0.1, "non_speaking_duration": 2}'`

    **Description**
    - `energy_threshold`: Minimum audio energy to consider for recording. Greater the value, louder the voice should be.
    - `dynamic_energy_threshold`: Change considerable audio energy threshold dynamically.
    - `pause_threshold`: Seconds of non-speaking audio before a phrase is considered complete.
    - `phrase_threshold`: Minimum seconds of speaking audio before it can be considered a phrase - values below this are ignored. This helps to filter out clicks and pops.
    - `non_speaking_duration`: Seconds of non-speaking audio to keep on both sides of the recording.

    </details>

---

### Logging
> Logs are stored in `*.log` files in the `logs` directory.<br>
> Log files are cleaned up based on the `log_retention` time (in days) in env vars.<br>
> Log files are named after the process itself.
- **DEBUG** - Boolean flag to enable debug level for logging. Defaults to `False`
- **LOG_RETENTION** - Number of days to store the logs. Defaults to `10`

---

### Units
- **DISTANCE_UNIT** - Unit in which speed/distance should be measured. Defaults to `miles`
- **TEMPERATURE_UNIT** - Unit in which temperature should be measured. Defaults to `fahrenheit`

---

### Features

##### GitHub integrations
- **GIT_USER** - GitHub Username
- **GIT_PASS** - GitHub Token

---

##### News
- **NEWS_API** - API Key from [newsapi](https://newsapi.org/docs/client-libraries/python)

---

##### Near by locations/landmarks
- **MAPS_API** - API Key for maps from [Google](https://developers.google.com/maps/documentation/maps-static/get-api-key)

---

##### OpenAI ChatGPT integration
- **OPENAI_API** - API Key from [openai](https://platform.openai.com/account/api-keys)
- **OPENAI_MODEL** - GPT model to use. Defaults to `gpt-3.5-turbo`
- **OPENAI_TIMEOUT** - Number of seconds to wait for a response from GPT.
- **OPENAI_REUSE_THRESHOLD** - This is the threshold for sequence matching repeated requests. Defaults to `None`
> Setting the `OPENAI_REUSE_THRESHOLD` (**range:** `0.5` to `0.9`) will try to avoid hitting OpenAI API more frequently 
> for repeated identical requests.<br>
> This threshold is the `ratio` of acceptable result for `SequenceMatching` between a new request and 
> historically identical request.

---

##### [Email/SMS notifications](https://github.com/thevickypedia/gmail-connector)
- **GMAIL_USER** - Gmail account username to send and read emails.
- **GMAIL_PASS** - Gmail account password to send and read emails.
- **OPEN_GMAIL_USER** - Alternate gmail account username to send an SMS. (Defaults to `GMAIL_USER`)
- **OPEN_GMAIL_PASS** - Alternate gmail account password to send an SMS. (Defaults to `GMAIL_PASS`)
- **RECIPIENT** - Email address to which the emails from jarvis have to be received.

---

##### iOS integrations
- **ICLOUD_USER** - iCloud account username/email.
- **ICLOUD_PASS** - iCloud account password.
- **ICLOUD_RECOVERY** - Recovery phone number to activate lost mode on a target device - Example: `+11234567890`
- **PHONE_NUMBER** - To send SMS from Jarvis - Example: `+11234567890`

---

##### Calendar/Meeting integrations
- **ICS_URL** - Shared calendar URL to get meetings information from. Should end with `.ics`
- **MUTE_FOR_MEETINGS** - Boolean value to disable the listener during meetings. Defaults to `False`
- **EVENT_APP** - To read events from `outlook` or `calendar` application in `macOS`. Defaults to `None` <br>
:bulb: &nbsp; When `calender` is used, the name of the _calendar_ within the `Calendar.app` should be **Jarvis** <br>

---

##### Background scans [Defaults to 1 hour]
- **SYNC_MEETINGS** - Interval in seconds to generate ``meetings`` information using an `ics` URL.
- **SYNC_EVENTS** - Interval in seconds to generate ``events`` information using `calendar` or `outlook` application.

---

##### Scheduled
- **WEATHER_API** - API Key from [openweathermap](https://openweathermap.org/) 
- **WEATHER_ALERT** - Time (in 12h `%I:%M %p` format) when the weather alert should be fired - Example: `09:00 AM`
  - **WEATHER_ALERT_MIN** - Degrees below which alert has to be fired.
  - **WEATHER_ALERT_MAX** - Degrees above which alert has to be fired.
  > Alerts in SMS and Email if temperature is higher than `WEATHER_ALERT_MAX` or lower than `WEATHER_ALERT_MIN` or severe weather warnings.<br>
  > This feature can also be enabled from `automation.yaml` by using the keyword `weather` in phrase for the `task`
- **CRONTAB** - Runs external tasks using cron expressions. Needs to be stored as env var.
  <details>
  <summary><strong><i>Sample value</i></strong></summary>

  ```yaml
  [
    "0 0 * * 1-5/2 find /var/log -delete",
    "0 5 * * 1 tar -zcf /var/backups/home.tgz /home/"
  ]
  ```
  </details>

---

##### [Wi-Fi Controls](https://github.com/thevickypedia/pywifi-controls)
- **WIFI_SSID** - SSID of the wireless connection.
- **WIFI_PASSWORD** - Password for the wireless connection.
- **CONNECTION_RETRY** - Frequency in seconds to check for an active internet connection. Defaults to 10 seconds.

---

##### [VPNServer](https://github.com/thevickypedia/vpn-server) integration
- **VPN_USERNAME** - Username to create vpn-server. Defaults to profile username.
- **VPN_PASSWORD** - Password to authenticate vpn-server. Defaults to profile password.
- **VPN_KEY_PAIR** - Name of the PEM file and key pair to spin up the ec2 instance.
- **VPN_HOSTED_ZONE** - Domain name for the hosted zone.
- **VPN_SUBDOMAIN** - Alias record name to access VPN server.
- **VPN_INFO_FILE** - JSON file for VPN information to be stored.
- **VPN_SECURITY_GROUP** - Name of the security group to be created in AWS.

---

##### [Car Controls](https://github.com/thevickypedia/Jarvis/blob/master/jarvis/modules/car) - Applies only for JLR vehicles subscribed to `InControl` application.
- **CAR_EMAIL** - Email address to log in to InControl API.
- **CAR_PASS** - Password to authenticate InControl API.
- **CAR_PIN** - InControl PIN.

---

##### [Garage Controls](https://github.com/thevickypedia/Jarvis/blob/master/jarvis/modules/myq/myq.py) - Applies only for garages using [MyQ garage controller](https://www.myq.com/products/smart-garage-control).
- **MYQ_USERNAME** - Email address to log in to MyQ API.
- **MYQ_PASSWORD** - Password to authenticate MyQ API.

---

##### [Telegram Bot](https://github.com/thevickypedia/Jarvis/blob/master/jarvis/executors/telegram.py) integration
- **BOT_TOKEN** - Telegram BOT token.
- **BOT_CHAT_IDS** - List of userID/chatID to authorize.
- **BOT_USERS** - List of usernames to authorize.

**Specific to [telegram-webhook](https://github.com/thevickypedia/telegram-webhook)**

- **BOT_WEBHOOK** - Webhook URL. _Tries to get `public_url` if using `ngrok`_
- **BOT_WEBHOOK_IP** - Webhook IP address. _(Not necessary, unless there is an alias record in front of the reverse proxy)_
- **BOT_ENDPOINT** - Endpoint to use for telegram bot interaction. Defaults to `/telegram-webhook`
- **BOT_SECRET** - Secret to be set in the webhook to make sure the messages are only coming from the webhook set by the user.
- **BOT_CERTIFICATE** - File path for the public certificate in `PEM` format. _(Not required if webhook behind an SSL signed by a well known CA)_

---

##### [OS Agnostic Voice Model](https://github.com/thevickypedia/Jarvis/blob/master/jarvis/modules/audio/speech_synthesis.py)
- **SPEECH_SYNTHESIS_TIMEOUT** - Timeout to connect to the docker container that processes text to speech requests.
- **SPEECH_SYNTHESIS_VOICE** - Voice for the speech synthesis model. Defaults to author's favorite.
- **SPEECH_SYNTHESIS_QUALITY** - Quality of speech synthesis conversion. Defaults to `medium`. <br>
    <details>
    <summary><strong><i>To enable independent speech-synthesis</i></strong></summary>

    ```shell
    docker run \
        -it \
        -p 5002:5002 \
        -e "HOME=${HOME}" \
        -v "$HOME:${HOME}" \
        -v /usr/share/ca-certificates:/usr/share/ca-certificates \
        -v /etc/ssl/certs:/etc/ssl/certs \
        -w "${PWD}" \
        --user "$(id -u):$(id -g)" \
        thevickypedia/speech-synthesis
    ```

    :bulb: &nbsp; Speech Synthesis can run on a docker container for better voices but, response might be negligibly slower. If you don't have docker installed or simply don't want to use it, set the `SPEECH_SYNTHESIS_TIMEOUT` env var to 0. This is also done automatically if failed to launch a docker container upon startup.

    </details>

---

##### [Offline communicator](https://github.com/thevickypedia/Jarvis/blob/master/jarvis/executors/offline.py)
- **OFFLINE_PORT** - Port number to initiate offline communicator. Defaults to `4483`
- **OFFLINE_PASS** - Secure phrase to authenticate offline requests. Defaults to `OfflineComm`
- **WORKERS** - Number of uvicorn workers (processes) to spin up. Defaults to `1`

---

##### Stock Portfolio
- **ROBINHOOD_USER** - Robinhood account username.
- **ROBINHOOD_PASS** - Robinhood account password.
- **ROBINHOOD_QR** - Robinhood login [QR code](https://robinhood.com/account/settings)

---

##### API Features
- **ROBINHOOD_ENDPOINT_AUTH** - Authentication token to access the robinhood portfolio which is generated every hour. _(only available when `author_mode` is enabled)_
- **SURVEILLANCE_ENDPOINT_AUTH** - Token to access webcam live feed via Jarvis API.
- **SURVEILLANCE_SESSION_TIMEOUT** - Session time out for `/surveillance`. Defaults to 300 seconds.
- **STOCK_MONITOR_API** - API key(s) to skip OTP validation for `/stock-monitor` endpoint.
    > Entry should be a dictionary of with email as `key` and `token` as value. Eg: `'{"user@example.com": "@lfaROm$o"}'`

---

##### Custom Feature Flag
- **AUTHOR_MODE** - Enables robinhood portfolio scan (every hour) and open-source stock monitoring (every 15 minutes). Defaults to `False`
