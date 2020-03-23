Nachdem nun der ESP8266 fröhlich seine Daten ins MQTT schiebt muss nun die Steuerung in FHEM aufgebaut werden.

## Basiskonfiguration
Es wird davon ausgegangen das in FHEM bereits ein MQTT Server Device definiert ist.
* Mosquitto Server via **MQTT** Modul
* oder ein FHEM eigener MQTT Broker via **MQTT_SERVER** Modul

Gehen wir davon aus das der ESP8266 über die Weboberfläche analog des [Minimalbeispiels](Beispiel-Minimal-Installation) wie folgt konfiguriert wurde:
* Hostname: PumpControl
* 1 Ventil mit dem SubTopic: Ventil1

In FHEM wird daher der ESP8266 wie folgt definiert:
<pre>
defmod PumpControl MQTT_DEVICE
attr PumpControl publishSet_Ventil1-on-for-timer PumpControl/Ventil1/on-for-timer
attr PumpControl stateFormat WaterLevel%
attr PumpControl room Bewaesserung
attr PumpControl subscribeReading_raw PumpControl/raw
attr PumpControl subscribeReading_WaterLevel PumpControl/level
attr PumpControl subscribeReading_Threads PumpControl/Threads
attr PumpControl subscribeReading_Ventil1 PumpControl/Ventil1/state
</pre>

## Automatisierung
Zum Zwecke der Automatisierung haben wir bereits einen Bodenfeuchtesensor (BF_Tomaten) in FHEM definiert, der einen prozentualen Wert im Reading moisture liefert. Dies kann zb. ein Bluetooth Xiaomi Plant Sensor, ein Vegetronix Bodenfeuchtesenor o.ä. sein. Weiterhin ist zur Wetterabhängigen Bewässerung ein PROPLANTA Device (Agroweather) definiert.
Die einzelnen Schwellwerte werden über UserReadings eingestellt. Das ermöglicht später auch eine TabletUI Integration.

Das DOIF arbeitet wie folgt:
Sobald der eingestellte Bodenfeuchtewert unterschritten wird (hier: 29%) und der prognostizierte Niederschlag des aktuellen Tages ebenfalls unter dem eingestellten Schwellwert (hier: 3mm) liegt, wird das Bewässerungsventil für 300 sekunden geöffnet.
**Oder** der Bodenfeuchtewert liegt noch weiter darunter (hier: 25%), dann wird unabhängig des erwarteten Niederschlags das Ventil für 300sek geöffnet. Das ist zb. dann relevant wenn NIederschlag erwartet wird, aber es trotzdem nicht regnet ;)

<pre>
defmod DOIF_Bew_Tomaten DOIF ([BF_Tomaten:moisture]<=[$SELF:2-treshold-moisture,99] and [?AgroWeather:fc0_rain]<=[$SELF:2-treshold-rain,99])
  (set PumpControl Ventil1-on-for-timer [$SELF:0-duration])
DOELSEIF
([BF_Tomaten:moisture]<=[$SELF:1-treshold-moisture,99] )
  (set PumpControl Ventil1-on-for-timer [$SELF:0-duration])
DOELSE

attr DOIF_Bew_Tomaten disable 0
attr DOIF_Bew_Tomaten do always
attr DOIF_Bew_Tomaten readingList 1-treshold-moisture 2-treshold-moisture 2-treshold-rain 0-duration
attr DOIF_Bew_Tomaten room Bewaesserung
attr DOIF_Bew_Tomaten verbose 3

setstate DOIF_Bew_Tomaten 2018-07-17 16:57:01 0-duration 300
setstate DOIF_Bew_Tomaten 2019-08-31 17:06:16 1-treshold-moisture 25
setstate DOIF_Bew_Tomaten 2019-08-31 17:06:10 2-treshold-moisture 29
setstate DOIF_Bew_Tomaten 2019-07-12 18:54:54 2-treshold-rain 3.0
</pre>

## Visualisierung im TabletUI
<img align="right" width="400" height="200" src="images/examples/FHEMIntegration/tabletui_settings.png">
Hier ein Beispiel wie eine Visualisierung aussehen könnte. Das Sprinkle Symbol zeigt, ob das Ventil geöffnet/geschlossen ist. Mit einem Druck auf das Symbol wird ein Schaltvorgang (on-for-timer) sofort ausgelöst. Ein weiterer Druck schließt das Ventil vorzeit vor Ablauf des on-for-timers.
<br><br>
Die Anzeigen der Bodenfeuchte, des Nährstoffgehaltes und der Batterie zustand beziehen sich auf den eingesetzten Bodenfeuchtesensor, hier ein Bluetooth Xiaomi Plant Sensor.
<br><br>
Mit dem Settings Symbol ganz  rechts öffnet sich das Settings Menü mit dem man die im Device definierten Userreadings einstellen kann.
<br><br>
Der Schalter für die Automatik aktiviert/deaktivert das DOIF.

[[images/examples/FHEMIntegration/tabletui_anzeige.png]]

Als Erstes muss das Template " **template_garden_sprinkle.html** " definiert werden. Dieses kann unverändert, 1:1 übernommen werden. Anschließend kann das Template im eigentlichen TabletUI Code eingebettet und mit Parametern gefüllt verwendet werden.

    <div class="hbox">
        <div class="vbox">
          <div class="large darker thin cell">letztmalig:</div>
          <div data-type="label" data-device="par_PumpControl_dev"
               data-get="par_PumpControl_Ventil_dev"
               class="timestamp">
          </div>
        </div>
        <div class="vbox">
          <div class="large darker thin cell">Status</div>
          <div data-type="switch"
               data-device="par_PumpControl_dev"
               data-get-on="1"
               data-get-off="0"
               data-set-on="[par_DOIF_Bew:0-duration]"
               data-set-off="1"
               data-get="par_PumpControl_Ventil_dev"
               data-set="par_on-for-timer"
               data-icon="oa-sani_sprinkling">
          </div>
        </div>
        <div class="vbox">
          <div class="large darker thin cell">aktuelle Feuchte</div>
          <div data-type="label" data-device="par_BF_dev"
               data-get="moisture"
               class="bigger thin orange">
          </div>
        </div>
        <div class="vbox">
          <div class="large darker thin cell">Nährstoffgehalt</div>
          <div data-type="label" data-device="par_BF_dev"
               data-get="fertility"
               class="bigger thin orange">
          </div>
        </div>
        <div class="vbox">
          <div class="large darker thin cell" >Automatik:</div>
          <div data-type="checkbox" data-device="par_DOIF_Bew"
               data-get="mode"
               data-get-on="enabled" data-get-off="disabled"
               data-set-on="enable" data-set-off="disable"
               class="">
          </div>
        </div>
        <div data-type="symbol" data-device="par_BF_dev" data-get="batteryLevel"
             data-states='["0","15","25","50","75"]'
             data-icons='["oa-measure_battery_0","oa-measure_battery_25","oa-measure_battery_50","oa-measure_battery_75","oa-measure_battery_100"]'
            data-colors='["#ad3333","#ad3333","SeaGreen","SeaGreen","SeaGreen"]'>
        </div>
        <div data-type="popup"
             data-height="260px"
             data-width="600px"
             data-mode="fade">
          <div data-type="push"
               data-icon="oa-edit_settings"
               data-background-icon="">
          </div>
          <div class="dialog">
            <header>Settings</header>
            <div class="hbox"> <div clas="vbox">
              <div class="large darker thin cell" >mit Bodenfeuchte:</div>
              <div data-type="spinner"
                   data-device="par_DOIF_Bew"
                   data-get="2-treshold-moisture"
                   data-set="2-treshold-moisture"
                   data-min="0"
                   data-max="100"
                   data-gradient-color='["blue","red"]'
                  class="bigger thin orange valueonly">
              </div>
              <div class="large darker thin cell" >und Regen weniger als (in mm):</div>
              <div data-type="spinner"
                   data-device="par_DOIF_Bew"
                   data-get="2-treshold-rain"
                   data-set="2-treshold-rain"
                   data-min="0"
                   data-max="10"
                   data-step="0.1"
                   data-gradient-color='["blue","red"]'
                   class="bigger thin orange valueonly">
              </div>
            </div>
            <div clas="vbox">
              <div class="large darker thin cell" >oder Bodenfeuchte:</div>
              <div data-type="spinner"
                   data-device="par_DOIF_Bew"
                   data-get="1-treshold-moisture"
                   data-set="1-treshold-moisture"
                   data-min="0"
                   data-max="100"
                   data-gradient-color='["blue","red"]'
                   class="bigger thin orange valueonly">
              </div>
              <div class="large darker thin cell" >Dauer in s:</div>
              <div data-type="spinner"
                   data-device="par_DOIF_Bew"
                   data-get="0-duration"
                   data-set="0-duration"
                   data-min="0"
                   data-max="1000"
                   data-step="60"
                   data-gradient-color='["blue","red"]'
                   class="bigger thin orange valueonly">
              </div>
            </div></div>
          </div>
        </div>
      </div>

Derf folgende Codeblock wird dann in die eigentliche TabletUI Seite aufgenommen. Die Parameter müssen ggf nach den vorherrschenden Namensgebungen angepasst werden.

    <li data-row="4" data-col="5" data-sizex="7" data-sizey="1">
      <header>Bewässerung Tomaten</header>
      <div data-template="template_garden_sprinkle.html"
      data-parameter='{"par_BF_dev":"BF_Tomaten",
                       "par_PumpControl_dev":"PumpControl",
                       "par_PumpControl_Ventil_dev":"Ventil1",
                       "par_on-for-timer":"Ventil1-on-for-timer",
                       "par_DOIF_Bew":"DOIF_Bew_Tomaten"}'>
      </div>
    </li>

Die Parameter bedeuteten folgendes:
| Parameter | Bedeutung  | Beispiel | 
| :--- | :--- | :--- |
| par_BF_dev                | Das Device des Bodenfeuchtesensors | BF_Tomaten|
| par_PumpControl_dev       | Das MQTT Device der PumpControl Instanz die das Ventil steuert | PumpControl |
| par_PumpControl_Ventil_dev| Das in der PunpControl Instanz definierte Subtopic zum Ventil | Ventil1 |
| par_on-for-timer          | Die on-for-timer Definition zu dem Ventil in der MQTT PumpControl Instanz | valve3-on-for-timer |
| par_DOIF_Bew              | Das Device des dazugehörigen DOIF´s |DOIF_Bew_Tomaten | 

