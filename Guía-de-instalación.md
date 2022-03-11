# Alexa Actions Wiki

Traducción de la Wiki original de [@keatontaylor](https://github.com/keatontaylor/alexa-actions/wiki) con las adaptaciones necesarias para utilizarlo en **español**

Recomiendo mirar la wiki original y darle el agradecimiento oportuno a su autor :)

### Ejemplo

Alexa: "Parece que estás solo en casa. ¿Deseas que ponga un poco de música?"

Tú: "Si"

> Jazz suave ;)

---

# Instrucciones


## Requisitos y configuración en Home Assistant

Las notificaciones accionables con Alexa requieren tener instalado el componente [Alexa Media Player](https://github.com/custom-components/alexa_media_player) a través de [HACS](https://hacs.xyz)

Adicionalmente hay que crear una nueva entidad de tipo input_text necesaria para el funcionamiento de esta skill.

```
input_text:
  alexa_actionable_notification:
    name: Alexa Actionable Notification Holder
    max: 255
    initial: '{"text": "This is a test of the alexa actions custom skill. Did it work?", "event": "actionable.skill.test"}'
```

## Creación de la Skill Alexa personalizada

Ahora tenemos que crear una nueva Skill en la web de desarrolladores de Alexa. Esta skill será invocada desde Home Assistant a través de Alexa Media Player.

1. Entra en https://developer.amazon.com/alexa/console/ask y haz login con el mismo usuario que en tus dispositivos Alexa
1. Haz clic en "Create Skill" en la parte superior derecha
1. Ponle nombre a tu skill y en la opción "Choose a model to add to your skill" selecciona "Custom"
1. Asegúrate de seleccionar "Alexa-Hosted (Python)"
1. Haz clic en "Create Skill"
1. Selecciona el template "Hello World Skill"
1. Selecciona "Choose" en la parte superior derecha para crear la skill

Amazon tardará unos segundos en provisionar la nueva Skill

Cuando esté listo te encontrarás una página de este tipo:
![](https://github.com/ccorderor/alexa-actions/blob/master/screenshots/skill-page.png?raw=true)

Selecciona el idioma español

### Configuración de la Skill

Una vez que está creada la Skill, tenemos que realizar las configuraciones necesarias para que pueda conectarse con nuestro Home Assistant

> Note: Asegúrate de utilizar el mismo idioma en la Skill que en tus dispositivos Echo.

**Cambiar la invocación por defecto**
1. En el tab `Build` tab de la console Alexa Developer, ve a la sección `Invocation` 
1. Cambia la invocación `change me` a `custom actions`
1. Guarda el modelo pulsando en `Save Model`


**Añadiendo el manifest para la Skill**

1. Recupera el fichero locale_es_es.json en [repository](https://github.com/ccorderor/alexa-actions/blob/master/skill-manifests/locale_es_es.json)
1. En la consola Alexa Developer, en la barra izquierda, dentro de Interaction Model, encontrarás la opción `JSON Editor`. Pulsa en ella y copia el contenido del fichero locale_es_es.json
1. Pulsa `Build Model` y revisa que el proceso termine sin errores


**Configuración del Account Linking**

Esta Skill solo funcionará a través de la función `account linking` que nos permitirá logarnos en nuestro Home Assistant y obtener un token

> Nota importante: Esta skill solo funcionará si tu acceso a Home Assistant está disponible desde Internet, ya sea con la apertura de puertos en el router o con el uso de Nabu Casa (Home Assistant Cloud). Si utilizas el acceso remoto directamente accediendo al puerto 8123 (cosa que NO deberías hacer), tendrás que añadir manualmente un TOKEN de larga duración en el fichero `lambda_function.py`

1. En el menú izquierdo localiza la opción "Tools". Dentro de esta opción encontrarás la opción "Account Linking".
1. Activa la opción "Do you allow users to create an account or link to an existing account with you?" 
1. Al activar esta opción se activará "Allow users to enable skill without account linking (Recommended)." Desactiva esta opción
1. En la opción `Authorization URI` introduce la URL de tu home assistant seguida de `/auth/authorize` (Ejemplo: `https://myhomeassistant.com/auth/authorize`
1. En la opción `Access Token URI` introduce la URL de tu home assistant seguida de `/auth/token` (Ejemplo: `https://myhomeassistant.com/auth/token`)
1. En el campo Client ID introduce:
  * `https://pitangui.amazon.com/` si estás en US
  * `https://layla.amazon.com/`  si estás en EU
  * `https://layla.amazon.co.uk/` si estás en UK (puede que necesites la URL US o EU)
  * `https://alexa.amazon.co.jp/` si estás en JP o AU

7. En `Client Secret` escribe cualquier cosa
8. En "Your Authentication Scheme" selecciona "Credentials in request body"
9. Finalmente, haz clic en "add scope" y escribe "smart_home"
10. Pulsa en guardar

**Añadir el código**

Necesitarás añadir los siguientes ficheros de este repositorio (modificados para el idioma **español**): _requirements.txt_, _lambda_function.py_, _language_strings.json_, and _prompts.py_

En la consola Alexa Developer:

1. Pulsa en el tab "Code"
1. En la columna izquierda verás los ficheros _lambda_function.py, requirements.txt and utils.py_
1. Copia el código de `lambda_function.py` reemplanzando el código del mismo fichero en la consola lambda_function.py
1. En el propio fichero `lambda_function.py`, modificar el parámetro HOME_ASSISTANT_URL con la URL de tu Home Assistant (sin `/` final) 
1. Si tu certificado SSL está autofirmado, no olvides modificar el parámetro VERIFY_SSL a False
1. Copiar el contenido del fichero `requirements.txt` reemplazando el contenido 
1. Crear el fichero `language_strings.json` y copiar el contenido
1. Crear el fichero `prompts.py` y copiar el contenido
1. Finalmente pulsa en `Deploy` y espera unos segundos o minutos a que se realice el despliegue


### Activación de la Skill

Finalmente tienes que ir a la app de Alexa en tu móvil y activar la skill que acabas de crear. La encontrarás en la opción "tus skills" haciendo scroll hacia la derecha hasta encontrar la opción "dev"

Activa la skill. Te pedirá que te identifiques en tu Home Assistant.

Listo!

## Creamos la primera notificación accionable de prueba

**Creating the script**

Este script te resultará útil para poder invocarlo desde cualquier automatización:

```
script:
  activate_alexa_actionable_notification:
    description: 'Activates an actionable notification on a specific echo device'
    fields:
      text:
        description: 'The text you would like alexa to speak.'
        example: 'What would you like the thermostat set to?'
      event_id:
        description: 'Correlation ID for event responses'
        example: 'ask_for_temperature'
      alexa_device: 
        description: 'Alexa device you want to trigger'
        example: 'media_player.bedroom_echo'
    sequence:
      - service: input_text.set_value
        data:
          entity_id: input_text.alexa_actionable_notification
          value: '{"text": "{{ text }}", "event": "{{ event_id }}"}'
      - service: media_player.play_media
        data:
          entity_id: "{{ alexa_device }}"
          media_content_type: skill
          media_content_id: <Your Skill ID>
```

Reemplaza `<Your Skill ID>` con el id de tu skill. Lo podrás encontrar en la consola [Alexa Developer](https://developer.amazon.com/alexa/console/ask) haciendo clic en "View Skill ID"

**Triggering the Actionable Notification**

Podemos lanzar una automatización accionable con un ejemplo de este tipo:

```
automation:
  - alias: Front door left unlocked for 5 mins
    trigger:
      platform: state
      entity_id: lock.front_door
      to: 'on'
      for:
        minutes: 5 

    action:
      - service: script.activate_alexa_actionable_notification
        data_template:
          text: 'The front door has been unlocked for 5 mins, would you like me to lock it?'
          event_id: 'actionable_notification_lock_left_unlocked'
          alexa_device: 'media_player.living_room_echo'
```

**Acciones de respuesta**

When the user says yes or no the custom component will trigger an event in Home Assistant that can be used for automations to perform actions based on how the user responds. For example, the above automation is using the event_id: `actionable_notification_lock_left_unlocked` so if they respond with "yes" you can capture that even with an automation like:

Las acciones de retorno llegarán como eventos a Home Assistant. El nombre del evento lo definirás al invocar la automatización y el response type será el que corresponda al a respuesta que hayas dado.

```
automation:
  - alias: Lock the door via actionable notification
    trigger:
      platform: event
      event_type: alexa_actionable_notification
      event_data:
        event_id: actionable_notification_lock_left_unlocked
        event_response_type: ResponseYes
        
    action:
      - service: lock.lock
        entity_id: lock.front_door
```

En el repositorio original hay seis tipos de respuestas posibles, pero en la práctica sólo funcionan las siguientes:

1. ResponseYes - La respuesta ha sido "si"
1. ResponseNo - La respuesta ha sido "no"
1. ResponseNumeric - La respuesta es un valor numérico
1. ResponseDuration - La respuesta es una duración temporal
1. ResponseSelection - La respuesta es una selección predefinida entre aquellas configuradas en la skill 

> Nota: No es necesario escuchar todos los tipos de respuesta, solo aquellos para los que queramos hacer algo.

### Repositorio original

No olvides visitar el [repositorio original de @keatontaylor](https://github.com/keatontaylor/alexa-actions/wiki) para encontrar la información original en inglés.

