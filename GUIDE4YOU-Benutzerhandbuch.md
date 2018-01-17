'''GUIDE4YOU''' ist ein [http://www.openlayers.org OpenLayers 4]-basierter Kartenclient.

Der Kartenclient bietet folgende '''Kernfeatures:'''
* Responsive Design
* Frei konfigurierbar
* Multilingual
* Umfangreiche API
** Querystring
** JavaScript
* Quellenunabhängige Suche
** Mit Autocomplete (sofern von Quelle unterstützt)

Ebenfalls bieten wir eine speziell auf den Kartenclient abgestimmte [[Guide4you Server Online Hilfe|Serverkomponente]] an.

'''Demos''' sind hier zu finden:
* [http://mapper.benndorf.de/GUIDE4YOUdemo/koeln/client/client.html NetCologne]
* [http://mapper.benndorf.de/GUIDE4YOUdemo/siegburg/client.html Siegburg]

== Konfiguration ==

Zunächst werden Konzepte dargestellt, die in den den Konfigurationsdateien wiederholt verwendet werden. Dann wird die Layer-Konfiguration behandelt und hiernach die Konfiguration der Software selbst.

Die beiden wesentlichen Konfigurationsdateien sind die Karten-Konfiguration und die Layer-Konfiguration.

Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration], [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-LayerConfig Layer-Konfiguration].

=== Allgemeines ===

Alle Konfigurationsdateien liegen im Wesentlichen im JSON-Format vor, allerdings mit der Möglichkeit, mit <code>//</code> eingeleitete Kommentare einzufügen. Es empfiehlt sich, bei diesen Dateien das Benennungsschema <code>«name».commented.json</code> beizubehalten, da so einerseits sichtbar ist, dass es sich nicht um gewöhnliches JSON handelt, gleichzeitig aber von einem geeigneten Editor automatisch die passende Syntaxhervorhebung verwendet wird.

Es stehen eine große Zahl von Einstellmöglichkeiten zur Verfügung. Dabei werden interne Konfigurationsparameter sowie die API von OpenLayers genutzt. Damit diese Dokumentation nicht den Rahmen sprengt, finden Sie im Text wiederholt Verweise auf die [http://openlayers.org/en/master/apidoc/ OpenLayers-API-Dokumentation] und [https://klausbenndorf.github.io/guide4you/ GUIDE4YOU-API-Dokumentation] als Quelle für weitere Informationen.

==== Multilingualität ====

GUIDE4YOU unterstützt die Darstellung in unterschiedlichen Sprachen. Aktuell besteht die Möglichkeit, zwischen einer Anzeige auf Deutsch und einer auf Englisch zu wechseln. Bei Bedarf können problemlos weitere Sprachen in die Sprachdatei eingepflegt werden. Die meisten Texte sind auch schon in Polnisch und Niederländisch verfügbar.

===== Angabe von Texten als Zeichenfolgen =====


Wenn Sie den Wert für <code>«schluessel»</code> als Zeichenfolge angeben, erscheint der angegebene Text unabhängig von der gerade aktiven Sprache. 

Beispiel:

 "«schluessel»": "Hotel"

Für eine mehrsprachige Website sollte diese Möglichkeit nicht genutzt werden.

===== Angabe übersetzbarer Texte als Objekte =====

Wenn Sie den Wert für «schluessel» als Objekt angeben, hat das Objekt folgende Form:
 "«schluessel»": {
 	"de":	"Stra&amp;szlig;en",
 	"en":	"Roads",
 	"tr":	"Yollar"
 }

Hierbei ist der jeweilige Schlüssel ein Bezeichner für die Sprache, in der der Text vorliegt. Die Soft­ware wählt die anzuzeigende Zeichenfolge folgendermaßen aus:

# Ist die ''aktive Sprache'' vorhanden, wird die zugehörige Zeichenfolge angezeigt.
# Ist die aktive Sprache nicht vorhanden, wird überprüft, ob die konfigurierte ''Standard­sprache'' vorhanden ist. Ist dem so, wird die zu dieser Sprache zugehörige Zeichenfolge angezeigt.
# Ist auch die eingestellte Standardsprache nicht vorhanden, wird als letzter Ausweg die in der Software fest vorgegebene ''Fallbacksprache'' "de" (Deutsch) verwendet.
# ''Bitte beachten Sie'': Der türkische Eintrag im Beispiel dient nur der Illustration; die grafische Benutzerschnittstelle unterstützt zur Zeit kein Türkisch.

==== Kodierung von Umlauten und anderen Sonderzeichen ====

Es ist sehr empfehlenswert, anzuzeigende Zeichen wie »ä«, »ö«, »ü«, »Ä«, »Ö«, »Ü« und »ß« als HTML-Entitäten zu kodieren, da es andernfalls je nach Webbrowser und Einstellungen zu vermeidbaren Darstellungsproblemen kommen kann.

Die in Deutschland gängigen Sonderzeichen und deren Kodierung finden Sie in der folgenden Tabelle:


{| class="wikitable"
!Zeichen
|ä
|Ä
|ö
|Ö
|ü
|Ü
|ß
|-
!Entität
|&amp;auml;
|&amp;Auml;
|&amp;ouml;
|&amp;Ouml;
|&amp;uuml;
|&amp;Uuml;
|&amp;szlig;
|-
|}

Eine Übersicht über die Entitäten für den vollständigen westeuropäischen Windows-Standard­zeichensatz finden Sie z.B. bei [http://www.w3schools.com/charsets/ref_html_ansi.asp W3Schools].

==== Proxies ====

Auf Grund der so genannte Same-Origin-Policy (SOP) verhindern Webbrowser, dass Skripte auf Inhalte zugreifen können, die von einer anderen Serveradresse als das ursprüngliche Skript stammen. Um dennoch auf Informationen (etwa Kartenmaterial) aus anderen Quellen zugreifen zu können, müssen die Daten über denselben Server umgeleitet werden, auf dem die Skripte vorliegen. Um dies zu bewerkstelligen, werden serverseitig Proxies betrieben. Um GUIDE4YOU mitzuteilen, welcher Proxy zu verwenden ist, geben Sie immer den relativen Pfad zum Proxy an, da der Rechnername zwingend mit dem des ausgeführten Skriptes übereinstimmen muss und somit vorgegeben ist.
Sie können sowohl einen globalen Proxy einstellen, der für alle Zugriffe verwendet wird, die von der SOP betroffen sind, als auch bei bestimmte Einstellungen einen spezifischen Proxy angeben. Eine typische Proxykonfiguration hat diese Form:

 "proxy": "proxy/proxy.php?csurl="

Damit gewisse Zugriffe über den Proxy geleitet werden, kann statt einem URL-String ein URL-Objekt übergeben.

 "url": {
 	"url": "some.url.de",
 	"proxy": "proxy/proxy.php?csurl=",
 	"useProxy": true
 }
 
Mit der Option useProxy kann die Verwendung des Proxies erzwungen oder vermieden werden. Wenn useProxy auf true gesetzt und kein lokaler Proxy angegeben ist, wird der global gesetzte proxy verwendet. Wenn useProxy nicht gesetzt ist und kein lokaler Proxy angegeben ist wird kein Proxy verwendet.
 
Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-URLConfig URL-Objekt]

==== Relative Ausrichtung ====

Relative Ausrichtungen in horizontaler und vertikaler Richtung geben Sie in GUIDE4YOU in Textform an. Folgende Ausrichtungen sind möglich:

{| class="wikitable"
!Wert
!horizontal
!vertikal
|-
|<code>bottom-left</code>
|links
|unterhalb
|-
|<code>bottom-center</code>
|zentriert
|unterhalb
|-
|<code>bottom-right</code>
|rechts
|unterhalb
|-
|<code>center-left</code>
|links
|zentriert
|-
|<code>center-center</code>
|zentriert
|zentriert
|-
|<code>center-right</code>
|rechts
|zentriert
|-
|<code>top-left</code>
|links
|oberhalb
|-
|<code>top-center</code>
|zentriert
|oberhalb
|-
|<code>top-right</code>
|rechts
|oberhalb
|}

==== Ortsangaben ====

Die folgenden Angaben gelten genau so nur, wenn die Option interfaceProjection auf "EPSG:4326" eingestellt ist.

Für die '''Position in Ost-West-Richtung''' geben Sie den Längengrad dezimal an, dabei liegen Orte mit positiven Angaben östlich des Nullmeridians.

Für die '''Position in Nord-Süd-Richtung''' geben Sie den Breitengrad dezimal an, dabei liegen Orte mit positiven Angaben nördlich des Äquators.

'''Orte''' geben Sie als Liste mit zwei Elementen an, dabei ist die erste Angabe der Längengrad, die zweite der Breitengrad, jeweils mit den gerade genannten Konventionen. Beispielsweise bezeichnet <code>[6.958, 50.9413]</code> den Punkt, an dem sich der Kölner Dom befindet.

Einen '''rechteckiger Bereich''' (engl. extent) auf der Karte geben Sie als Liste mit vier Elementen an, dabei geben der erste und zweite Wert den südwestlichsten Punkt, der dritte und vierte Wert den nordöstlichsten Punkt dieses Bereichs an.

==== Stilangaben ====

In GUIDE4YOU stehen fast alle Stiloptionen zur Verfügung, die von OpenLayersunterstützt werden. Diese Dokumentation behandelt nur einen Teil der möglichen Stiloptionen. Eine vollständige Über­sicht finden Sie in der [http://openlayers.org/en/master/apidoc/ol.style.Style.html OpenLayers-Dokumentation]. Die folgende Tabelle listet die grund­sätzlichen Stiloptionen auf:

{| class="wikitable"
!Option …
!steuert …
|-
|fill
|Fülloptionen (Fläche)
|-
|image
|Bildoptionen (Icon, Kreis, Polygon)
|-
|stroke
|Strichoptionen (Linie)
|-
|text
|Textoptionen
|-
|zIndex
|z-Index (steuert, welches Objekt welches verdeckt)
|}

===== fill =====

Mit der Stilangabe <code>fill</code> geben Sie die Fülloptionen für eine Fläche an. Als einzige Einstellung können Sie hier die Füllfarbe angeben, etwa wie im folgenden Beispiel ein halbtransparentes Gelb:

 "fill": {
 	"color":	"rgba(255,255,0,0.5)"
 }

===== stroke =====

Mit der Stilangabe <code>stroke</code> geben Sie die Strichoptionen für eine Linie (etwa die Begrenzungslinie einer Fläche an). Hier können Sie eine Strichbreite in Pixeln und eine Linienfarbe angeben, etwa eine vollständig deckende, zwei Pixel breite schwarze Linie wie in diesem Beispiel:
 "stroke": {
 	"width":	2,
 	"color":	"rgba(255,255,0,1)"	
 }

===== image =====

Welche Einstellungen die Stilangabe <code>image</code> zulässt, hängt davon ab, welchen type Sie angeben. Mögliche Werte sind <code>circle</code> und <code>icon</code>.
Zunächst ein gekürztes Beispiel für den Fall, dass Sie <code>circle</code> angeben:

 "image": {
 	"type": "circle",
 	"snapToPixel": true,
 	"radius": 5,
 	"fill": { … },
 	"stroke": { … }
 }

Zur Bedeutung von [[#fill|fill]] und [[#stroke|stroke]] vergleichen Sie bitte die entsprechenden Abschnitte.

Mit der Einstellung <code>radius</code> geben Sie den Radius des zu zeichnenden Kreises an.

Mit <code>snapToPixel</code> geben Sie an, ob die Darstellung an den physischen Pixeln des Bildschirms ausge­richtet werden soll (dies entspricht dem Wert true). Dies führt zu einer ungenaueren Darstellung, vermeidet aber Unschärfe in der Darstellung. Der Standardwert ist true. Weitere Informationen zu dieser Einstellung entnehmen Sie bitte der [http://openlayers.org/en/master/apidoc/ol.style.Circle.html OpenLayers-Dokumentation].

Nun ein Beispiel für den Fall, dass Sie für <code>type</code> den Wert <code>icon</code> angeben:
 "image": {
 	"type":	"icon",
 	"src":		"images/icons/marker.png",
 	"anchor":	[0.5, 0.5]
 }

Mit <code>src</code> geben Sie die URL an, unter der sich das anzuzeigende Icon befindet.

Mit <code>anchor</code> geben Sie an, wo sich der Anker des Icons befindet, das heißt die Stelle, worauf sich Positionsangaben beziehen. Im Beispiel ist dies die Mitte des Icons.

Eine Übersicht über die Vielzahl an weiteren Einstellungen für Icons entnehmen Sie bitte der [http://openlayers.org/en/master/apidoc/ol.style.Icon.html OpenLayers-Dokumentation].

===== zIndex =====

Der Z-Index bestimmt die Darstellungsreihenfolge überlappender Objekte. Eine detaillierte Erklärung bietet der [http://de.wikipedia.org/wiki/Z-Ordnung Wikipedia-Artikel zur Z-Ordnung].

===== text =====


Sie können bei der Stilangabe auch Texte angeben, die dann auf der Karte angezeigt werden. Die Dokumentation der hier zur Verfügung stehenden Einstellmöglichkeiten finden Sie in der [http://openlayers.org/en/master/apidoc/ol.style.Text.html OpenLayers-Dokumentation].

=== Layerkonfiguration ===

Mit Hilfe der Layerkonfigurationsdatei konfigurieren Sie die in der Karte zur Verfügung stehenden Layer. Dies sind die <code>baseLayers</code> (die Grundkarten), die <code>featureLayers</code> (Ebenen mit Features), die <code>fixedFeatureLayers</code> (von Benutzern nicht deaktivierbare Ebenen mit Features) und die <code>queryLayers</code> (Ebene, die das Ergebnis einer über die Querystring-API ausgeführten Datenbankabfrage anzeigt).

<code>baseLayers</code>, <code>featureLayers</code>, <code>fixedFeatureLayers</code> und <code>queryLayers</code> konfigurieren Sie mittels einer Liste von Objekten. Die einzelnen Objekte haben die Form

 {
 	"id":		«id»,
 	"title":	«objekt»,
 	"type": 	«string»,
 	"source":	«objekt»
 }

Abweichend hiervon haben die <code>queryLayers</code> zus&auml;tzlich eine Option <code>apiKey</code> und '''keine''' ID.

==== Angabe einer ID – "id" ====

Die IDs der Layer sind in der Beispielkonfiguration Zahlen, nicht-leere Zeichenfolgen wären jedoch ebenfalls möglich. Beispiele:

* <code>"id": 23</code>
* <code>"id": "Radwege"</code>

'''Die ID muss eindeutig sein''', da die Layer über ihre ID angesprochen werden.

Wenn Sie im Verlauf des Softwareeinsatzes Layer aus der Konfiguration gelöscht werden, sollten IDs nicht für neue Layer wiederverwendet werden. Dies würde zwar nicht die Funktion der Soft­ware beeinträchtigen, hätte aber zur Folge, dass bestehende Links, die über den Querystring anzuzeigender Layer konfiguriert haben, gegebenenfalls nicht mehr wie gewünscht funktionieren, da auch hier die Layer über ihre ID angesprochen werden.

==== Angabe des Layernamens – "title" ====

Layernamen werden für <code>baseLayers</code> und <code>featureLayers</code> zwingend benötigt, da diese dem Benutzer in der Layerauswahl angezeigt werden. Bei <code>fixedFeatureLayers</code> und <code>queryLayers</code> wird diese Angabe lediglich f&uuml;r die Anzeige in den Attributions benötigt (Vor der Quellenangabe jedes Layers erscheint immer der Titel des Layers).
Die Layernamen können Sie in zwei Formen angegeben, als Zeichenfolge oder als Objekt. Das Format ist unter [[#Unterstützung für mehrere Sprachen|Unterstützung für mehrere Sprachen]] dargestellt.

Beispiele:
 "title": "Hotel"
 "title": {
 		"de":	"Stra&ampszlig;en",
 		"en":	"Roads",
 		"tr":	"Yollar"
 }

==== Angaben zum Api-Schl&uuml;ssel (nur f&uuml;r queryLayer) ====

Die <code>queryLayers</code> m&uuml;ssen eine Option <code>apiKey</code> enthalten. Wenn dieser Schl&uuml;ssel in der URL der Karte verwendet wird, werden die ihm zugewiesenen Werte in die in der source angegebenen Url eingesetzt. Der ApiKey darf nur aus kleingeschriebenen Buchstaben bestehen und sollte m&ouml;glichst keine Umlaute enthalten.

Beispiel:
 <nowiki>{
 	"apiKey":	"dblay",
	"type":	"KML",
 	"source": {
 		"url":	"http://stadtplan.koeln.de/…?layername={apiValue,}"
 	}
 }</nowiki>

Wenn nun in diesem Beispiel an die Url des Kartenclients die Zeichenfolge <code>?dblay=layer1,layer3</code> angeh&auml;ngt wird, wird folgende Url zusammengesetzt: <nowiki>"http://stadtplan.koeln.de/…?layername=layer1,layer3"</nowiki>.

==== Angaben zur Datenquelle – "source" ====

Mit diesem Wert konfigurieren Sie Informationen zu den Datenquellen der Layer. Die Werte werden als Objekt angegeben, das mindestens die jeweilige URL und das Datenformat enthält. Der Typ der Datenquelle hängt von dem <code>type</code> Parameter des Layer-Objektes ab.

Beispiele für mögliche Datenformate:
* <code>OSM</code>, das OpenStreetMap-Format
* <code>WMS</code>, das WMS-Format. Einstellungen wie http://openlayers.org/en/master/apidoc/ol.source.ImageWMS.html.
* <code>KML</code>, ein XML-Format
* <code>GeoJSON</code>, ein JSON-Format

[https://klausbenndorf.github.io/guide4you/typedef/index.html#static-variable-LayerType Alle möglichen Datenformate]

Bei den URLs gibt es einige Besonderheiten, die im Anschluss an die Beispiele erläutert werden.

Mögliche Optionen für alle Layer:
* eine Attribution (Quelle) in dem Format, das unter [[#Unterstützung für mehrere Sprachen|Unterstützung für mehrere Sprachen]] dargestellt ist; die Option heißt <code>attribution</code>
* <code>useProxy</code> und <code>proxy</code> (siehe Abschnitt proxies)

Mögliche Optionen nur für FeatureLayer:
* einen Zeitraum in Millisekunden, nach dem die anzuzeigenden Daten neu geladen werden; die Option heißt <code>refresh</code>
* <code>loadingStrategy</code>, wenn hier "BBOX" angegeben wird, dann wird immer nur der Bereich geladen, der auch gerade angezeigt wird. In der URL kann dann mit den Parametern {bboxleft}, {bboxright}, {bboxbottom}, {bboxtop} und {resolution} die BBOX geladen werden.
* <code>bboxRatio</code>, wenn hier ein Wert groesser als 1 eingetragen, wird immer ein um diesen Faktor vergroesserter Bereich geladen, damit kleinere Verschiebungen kein Nachladen triggern.

Beispiele (»…« steht für einen ausgelassenen Teil der URL):

 "type": "OSM",
 "source": {
 	"url":		"<nowiki>http://{a-c}.tiles.koeln.de/tiles/kde/{z}/{x}/{y}.png</nowiki>",
 	"attribution": {
 		"de":	"(c) OpenStreetMap Mitwirkende",
 		"en":	"(c) OpenStreetMap contributers"
 	}
 }

 "type": "WMS",
 "source": {
 	"url": "http://129.206.228.72/cached/osm/service?",
 	"params": {
 		"FORMAT": "image/png",
 		"VERSION": "1.1.1",
 		"LAYERS": ["osm_auto:all"]
 	}
 }

 "type": "KML",
 "source": {
 	"url":		"<nowiki>http://www.koeln.de/apps/stadtplan/…?rand=</nowiki>",
 	"attribution":	"Stadt Koeln – offenedaten-koeln.de",
 	"refresh":	120000
 }

 "type": "KML",
 "source": {
 	"url":	"<nowiki>http://stadtplan.koeln.de/…?layername={dblayer,}</nowiki>"
 }

Wie Sie an den Beispielen sehen, enthalten die »URLs« spezielle Zeichenfolgen wie  »<code>{a-c}</code>«, »<code>{x}</code>«, »<code>{y}</code>«, »<code>{z}</code>«, die in den tatsächlich verwendeten URLs so nicht vorkommen.
* »<code>{a-c}</code>« steht für einen der Buchstaben »a«, »b« oder »c« und wird verwendet, um die Abfragelast auf die drei Server a.tiles.koeln.de, b.tiles.koeln.de oder c.tiles.koeln.de verteilen zu können.
* »<code>{x}</code>«, »<code>{y}</code>«, »<code>{z}</code>« sind Parameter, die eine bestimmte Kachel für die Darstellung der Karte festlegen.

Bei den <code>queryLayers</code> kommt noch der folgende Wert hinzu:
* »<code>{apiValue,}</code>« an dieser Stelle in der URL werden die Werte kommagetrennt in die URL eingef&uuml;gt (Es kann auch ein anderes Trennzeichen angegeben werden).

Eine Adresse, die sich beim ersten Beispiel ergeben würde, wenn für »<code>{x}</code>« der Wert <code>17017</code>, »<code>{y}</code>« der Wert <code>10978</code> und »<code>{z}</code>« der Wert <code>15</code> eingesetzt werden, wäre "<nowiki>http://a.tiles.koeln.de/tiles/kde/15/17017/10978.png</nowiki>".

==== Angaben zur Sichtbarkeit – "visible" & "alwaysVisible" ====

Der Parameter <code>visible</code> bestimmt, ob ein Layer anfangs sichtbar ist oder nicht, die Sichtbarkeit kann danach vom Benutzer durch den Layerselector ver&auml;ndert werden. Wenn der Parameter <code>alwaysVisible</code> gesetzt ist, dann ist dieser Layer immer sichtbar, auch wenn er nicht in der URL als sichtbarer Layer aufgef&uuml;hrt ist. Wenn dieser Layer kein fixedFeatureLayer ist, dann kann die Sichtbarkeit allerdings vom Benutzer wieder ver&auml;ndert werden.

==== Angaben zur Verf&uuml;gbarkeit - "available" ====

Wenn der Wert <code>available</code> auf false gesetzt ist, taucht der Layer nicht in dem Layerselector auf und kann auch nicht &uuml;ber die URLAPI sichtbar gemacht werden, es sei denn, er wurde als avaLay gelistet. Um die Priorit&auml;ten zu verdeutlichen, hier eine Tabelle:

{| class="wikitable"
|
|
!colspan=3|Config-Option <code>available</code>
|-
|
|
!true
!false
!nicht gesetzt
|-
!rowspan=3|URLAPI <code>avaLay</code> Parameter
!avaLay nicht gesetzt
|Layer verf&uuml;gbar
|Layer nicht verf&uuml;gbar
|Layer verf&uuml;gbar
|-
!id gesetzt
|Layer verf&uuml;gbar
|Layer verf&uuml;gbar
|Layer verf&uuml;gbar
|-
!id nicht gesetzt
|Layer nicht verf&uuml;gbar
|Layer nicht verf&uuml;gbar
|Layer nicht verf&uuml;gbar
|-
|}

==== Angaben zum Clustering - "cluster" ====

Wenn <code>cluster</code> auf <code>false</code> gesetzt wird, dann wird dieser Layer nicht im [[#clustering|Clustering]] berücksichtigt. Der Defaultwert ist <code>true</code>. Normalerweise ist kein Clustering verfügbar. Wenn Sie dieses Thema interessiert, kontaktieren Sie uns bitte.

==== "collapsed" ====
<code>true</code>: Im Layerselector eingeklappt, Standardwert

<code>false</code>: Im Layerselector ausgeklappt

=== Softwarekonfiguration ===

Mit Hilfe der Clientkonfigurationsdatei konfigurieren Sie das Erscheinungsbild des Clients sowie das Verhalten des Clients und der einzelnen Bedienelemente.

Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]

==== controls ====

In dem Controls-Konfigurationsobjekt ist zum einen ein Array mit dem Namen <code>onMap</code> enthalten und zum anderen die Konfigurationen für die unterschiedlichen Controls. Ob ein Control angezeigt wird oder nicht, hängt davon ab, ob es in dem onMap-Array oder innerhalb eines anderen Controls (via der Eigenschaft <code>contains</code>) enthalten ist, welches wiederum im onMap-Array enthalten ist. Identifiziert werden die Controls über den Namen, der vor dem Konfigurationsobjekt steht. Wenn ein Name vom hier in der Dokumentation aufgeführten Typ abweicht, muss die Eigenschaft <code>controlType</code> gesetzt werden.

Beispiel:

 "controls": {
 	"onMap": ["fastZoom", "toolbox"],
 	"toolbox": {
 		"contains": ["zoom", "zoom"]
 	}
 	"zoom": {
 		"duration": 400
 	},
 	"fastZoom": {
 		"controlType": "zoom",
 		"className": "another-zoom",
 		"duration": 50
 	}
 }

In diesem Beispiel werden der Karte 3 Zoom-Controls und ein Toolbox-Control hinzugefügt. Ein Zoom-Control, dessen Animation kürzer ist, wird direkt auf der Karte angezeigt und zwei identische Zoom-Controls werden innerhalb der Toolbox angezeigt. Um zwei Zooms der Karte hinzufügen zu können, die sich unterschiedlich verhalten, wird hier ein Name gewählt, der vom Controltyp abweicht (<code>fastZoom</code>).

Vollständige Parameterübersicht ('''hier sind alle möglichen Control Typen und deren vollständigen Parameter aufgelistet!'''): [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-ControlsConfig Controls-Konfiguration] ist Teil der [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]

===== onMap =====

Dies ist die wichtigste Konfigurationsoption innerhalb von controls. <code>onMap</code> ist eine Liste der darzustellenden Controls. Wenn ein Control nicht in dieser Liste oder in einem in <code>onMap</code> hinzugefügten Container-Control (d.h. controls, die die Eigenschaft <code>contains</code> haben) enthalten ist, wird es nicht angezeigt!

Beispiel:

 "onMap": ["searchbar", "attribution"]

===== Konfigurationsoptionen aller Controls =====

* <code>className</code>: Der CSS-Klassenname des Controls (anstelle des Standardwerts)
* <code>controlType</code>: Falls der Name des Controls (d.h. der Wert, der vor der Konfiguration des controls steht und der in dem onMap- und den contains-Arrays verwendet wird) von dem Controltyp abweicht, muss der Typ mit Hilfe dieser Option explizit angegeben werden.
* <code>target</code>: Die ID eines HTML-Elements in dem das Control dargestellt werden soll, anstatt auf der Karte zu erscheinen. Das Control muss immer noch im onMap-Array aufgeführt werden.
* <code>title</code>: Ein Titel für das Controlelement. Dieser wird z.B. für das Tooltip oder das TitledMenu verwendet. Das Format, in dem Sie diesen Menüabschnitt benennen können, ist unter [[#Unterstützung für mehrere Sprachen|Unterstützung für mehrere Sprachen]] dokumentiert.

 "title": {
 	"de": "Infos",
 	"en": "Information"
 }
 
Vollständige Parameterübersicht: [http://localhost/guide4you/docs/typedef/index.html#static-typedef-g4uControlOptions Control-Konfiguration]

===== Container =====

====== mobileControls ======

Wenn Sie als name oder controlType <code>mobileControls</code> angeben, wird ein Menu erzeugt, das mehrere andere Controls enthalten kann.
Mit der Option <code>contains</code> k&ouml;nnen Sie die Namen der Controls angeben, die in diesem Men&uuml; angezeigt werden sollen.
Die mobileControls werden nur angezeigt, wenn das [[#mobileLayout|mobileLayout]] aktiv ist.
* <code>visibleControls</code>: Wenn die Anzahl der in der contains-Option angegebenen Controls den Wert von visibleControls &uuml;bersteigt, werden Pfeiltasten nach links und/oder rechts angezeigt mit denen durch die Controls navigiert werden kann. (default: 5)

====== layerMenu ======

Wenn Sie als name oder controlType <code>layerMenu</code> angeben, wird ein Menu erzeugt, das mehrere andere Controls enthalten kann, die eingeklappt werden könnnen. Auf den Buttons erscheint jeweils der Titel des Controls.
Mit der Option <code>contains</code> können Sie die Namen der Controls angeben, die in diesem Menü angezeigt werden sollen.

====== toolbox ======

Wenn Sie als name oder controlType <code>toolbox</code> angeben, wird ein Menu erzeugt, das mehrere andere Controls enthalten kann.
Mit der Option <code>contains</code> k&ouml;nnen Sie die Namen der Controls angeben, die in diesem Men&uuml; angezeigt werden sollen.

===== areaMeasurementButton =====

Wenn Sie <code>areaMeasurementButton</code> angeben, wird eine Schaltfläche angezeigt, mit der Benutzer Fl&auml;chen auf der Karte messen können.
AreaMeasurementButton hat die gleichen Einstellungsmöglichkeiten wie distanceMeasurementButton.

===== arrowButtons =====

Mit <code>arrowButtons</code> können sie Richtungspfeile anzeigen, mit deren Hilfe die Karte verschoben werden kann.
* <code>animationDuration</code>: Dauer der Bewegungsanimation
* <code>animated</code>: Mit diesem Wert können Animationen ganz abgeschaltet werden.

===== attribution =====

<code>attribution</code> ist eine Anzeige für die Quellenangaben der Karten und Layer.

* <code>collapsible</code>:
Hiermit geben Sie an, ob die Anzeige der Quellenangaben eingeklappt werden kann.
* <code>collapsed</code>:
Hiermit geben Sie an, ob die Anzeige der Quellenangabe beim Start eingeklappt sein soll oder nicht.

Im folgenden Beispiel ist die Quellenangabe beim Start nicht eingeklappt, kann aber eingeklappt werden:

 "attribution": {
 	"collapsed":    false,
 	"collapsible":  true
 }

Bei vorhandener Attribution wird diese folgendermaßen dargestellt:

 Karte: ''Attribution der Basiskarte'' | ''Name des Layers'': ''Attribution des Layers''

===== layerSelector =====

<code>layerSelector</code> ist ein Auswahlmenü, mit dem Benutzer auswählen können, welche Grundkarte angezeigt wird. 
Wenn Sie hier einen Wert für title angeben, wird er als Name des Menüabschnitts mit den POI-Layern angezeigt.

===== distanceMeasurementButton =====

Wenn Sie <code>distanceMeasurementButton</code> angeben, wird eine Schaltfläche angezeigt, mit der Benutzer Distanzen auf der Karte messen können.

Mit Hilfe von der Option <code>style</code> stellen Sie ein, wie die Anzeige der Messung auf der Karte aussieht. Welche Einstellmöglichkeiten vorhanden sind entnehmen Sie bitte dem Abschnitt Stil­angaben.

Das folgende Beispiel zeigt bei dieser Option möglichen Angaben in verkürzter Form.

 "distanceMeasurement": {
 	"style":	{ … }
 }

===== documentationButton =====

Wenn Sie <code>documentationButton</code> angeben, wird eine Schaltfläche angezeigt, mit der Benutzer die Onlinehilfe öffnen können.
* <code>fileName</code>: Die json-Datei, in der die Hilfetexte f&uuml;r die Controls enthalten sind.

===== geolocationButton =====

<code>geolocationButton</code> ist eine Schaltfläche, mit der Benutzer ihre aktuelle Position anzeigen können.

* <code>animated</code>:
Gibt an, ob mit einem animierten Übergang zur Anzeige der aktuellen Position gewechselt wird oder diese unmittelbar angezeigt wird.
* <code>maxZoom</code>:
Gibt an wie weit der geolocationButton maximal reinzoomt.
* <code>style</code>:
Mit Hilfe von der Option <code>style</code> stellen Sie ein, wie die aktuell Position auf der Karte angezeigt wird. Welche Einstellmöglichkeiten vorhanden sind entnehmen Sie bitte dem Abschnitt [[#Stilangaben|Stilangaben]].

Das folgende Beispiel zeigt die bei dieser Option möglichen Angaben in verkürzter Form.

 "geolocationButton": {
 	"animated":	true,
 	"maxZoom":	13,
 	"style":	{ … }
 }

===== infoPage =====

Wenn Sie <code>infoPage</code> angeben, wird eine Schaltfläche angezeigt, mit der Benutzer eine Informationsseite angezeigt bekommen k&ouml;nnen.
Wenn die Option <code>attributions</code> nicht auf false gesetzt wird, enth&auml;lt die Informationsseite auch die Quellenangaben des Kartenmaterials und der POI's.
Mit der Option <code>contentURL</code> k&ouml;nnen Sie eine URL angeben, deren Inhalt auf der Informationsseite angezeigt wird.

===== languageSwitcherButton =====

Wenn Sie <code>languageSwitcherButton</code> angeben, wird eine Schaltfläche angezeigt, mit der Benutzer die Sprache der Benutzerschnittstelle umschalten können. Mehr zum Thema finden Sie unter dem Abschnitt [[#Multilingualität|Multilingualität]].

===== layerSelector =====

<code>layerSelector</code> ist ein Auswahlmenü, mit dem Benutzer auswählen können, welche Ebenen mit POIs (z.B. Kinos oder Theater) angezeigt werden. 
Wenn Sie hier einen Wert für title angeben, wird er als Name des Menüabschnitts mit den POI-Layern angezeigt.

===== linkGeneratorButton =====

Wenn Sie <code>linkGeneratorButton</code> angeben, wird eine Schaltfläche angezeigt, mit der Benutzer einen Link auf die aktuell dargestellte Karte anzeigen können, um diesen mit anderen zu teilen.

* <code>baseURL</code>: Dieser Parameter gibt an auf welchen Pfad sich der Link beziehen soll. Dies sollte der Pfad zu der HTML-Datei sein in der sich die Karte befindet. Dies ist relevant bei der Einbindung in Iframes.

Dieses Control ist nur verfügbar, wenn das URLAPIModule verwendet wird.

===== overviewMap =====

Wenn Sie <code>overviewMap</code> angeben, wird eine Übersichtskarte angezeigt. 
Die Option <code>collapsed</code> bewirkt, dass die Übersichtskarte beim Start eingeklappt ist erst nach Anklicken der zugehörigen Schaltfläche sichtbar ist.

Konfigurationsbeispiel:

 "overviewMap": {
 	"collapsed": false
 }

===== printButton =====

Wenn Sie <code>printButton</code> angeben, wird eine Schaltfläche angezeigt, mit der Benutzer die angezeigte Karte ausdrucken können.

===== printLogo =====

Wenn Sie <code>printLogo</code> angeben, wird auf dem Ausdruck der Karte ein Logo angezeigt.
* <code>src</code>: Der Pfad zu der Bilddatei, die als Logo angezeigt werden soll.
* <code>width</code>: Die Breite in Pixeln, auf die das Bild skaliert werden soll.
* <code>height</code>: Die H&ouml;he in Pixeln, auf die das Bild skaliert werden soll.
* <code>opacity</code>: Die Deckkraft des Bildes. Der Wert kann zwischen 0 und 1 liegen, hierbei entspricht 1 der urspr&uuml;nglichen Deckkraft des Bildes und bei 0 ist das Bild unsichtbar.

=====searchControl=====

Wenn Sie <code>searchControl</code> angeben, werden das Suchfeld, die Schaltfläche und (sofern Autocomplete unterstützt wird) während der Eingabe von Suchbegriffen eine Auswahlliste mit passenden Ortsangaben angezeigt.

In früheren Versionen hieß diese Option '''searchbar'''.

Da die Konfigurationsmöglichkeiten bei der Suche recht umfangreich sind, ist das nachfolgende Beispielkonfiguration in gekürzter Form angegeben:
 "searchControl": {
 	"fuzzySearchURL":		"<nowiki>http://…/findall.ashx?term={searchstring}&option=2</nowiki>",
 	"exactSearchURL":		"<nowiki>http://…/findall.ashx?term={searchstring}&option=1</nowiki>",
 	"autocompleteURL":		"<nowiki>http://…/autocomplete.ashx?term={searchstring}</nowiki>",
 	"proxy":			"ajaxproxy/ajaxproxy-koeln.php?csurl=",
 	"parser":			"G4USearchV2",
 	"style":			{ … },
 	"projectionOfServer":		"EPSG:4326",
 	"amountDropdownEntries":	6,
 	"autocompleteStart":		2,
 	"autocompleteDelay":		320,
 	"animated":			true,
 	"placeholder":			{
 		"de": "Suche …",
 		"en": "Search …"
 	}
 }

* '''fuzzySearchURL''', '''exactSearchURL''', '''autocompleteURL''': 
In <code>fuzzySearchURL</code>, <code>exactSearchURL</code> und <code>autocompleteURL</code> steht <code>{searchstring}</code> jeweils für die zu suchende Zeichenfolge.

{| class="wikitable"
!Einstellung
!Gibt die URL für die … an
|-
|<code>fuzzySearchURL</code>
|unscharfe Suche nach Absenden des Suchformulars
|-
|<code>exactSearchURL</code>
|exakte Suche nach Auswahl eines Punktes im Dropdown-Menü
|-
|<code>autocompleteURL</code>
|automatische Vervollständigung (also die Suchvorschläge)
|}

* '''proxy''' und '''useProxy''':
Die Option <code>proxy</code> können Sie verwenden, um für die Suchabfragen einen Proxy anzugeben, der vom global eingestellten abweicht. Weitere Informationen finden Sie unter [[#Proxies|Proxies]].
* '''parser''':
Mit der Option <code>parser</code> geben Sie an, wie die von den Suchen zurückgegebenen Ergebnisse verarbeitet werden. Damit die von der G4U-Suche gelieferten Suchergebnisse korrekt verarbeitet werden, muss diese Option auf <code>G4USearchV2</code> eingestellt bleiben. Ein weiterer möglicher Wert ist <code>nominatim</code>, falls Suchergebnisse der Nominatim-Engine von OpenStreetMap verwendet werden sollen.
* '''style''':
Mit der Option <code>style</code> stellen Sie ein, wie die Positionen der Suchergebnisse auf der Karte angezeigt werden. Welche Einstellmöglichkeiten vorhanden sind entnehmen Sie bitte dem Abschnitt [[#Stilangaben|Stilangaben]].
* '''projectionOfServer''':
Mit Hilfe von <code>projectionOfServer</code> geben Sie an, in welcher Projektion die Koordinaten der Suchergebnisse vorliegen, bei der G4U-Suche ist das EPSG:4326.
* '''amountDropdownEntries''':
Mit <code>amountDropdownEntries</code> geben Sie an, wie viele Vorschläge für Suchbegriffe maximal angezeigt werden.
* '''autocompleteStart''':
Mit <code>autocompleteStart</code> geben Sie an, ab wie vielen eingegebenen Zeichen Vorschläge für Suchbegriffe angezeigt werden. Der Standardwert ist 2.
* '''autocompleteDelay''':
<code>autocompleteDelay</code> ist die Zeit in Millisekunden, die nach dem letzten Tastendruck vergehen muss, damit eine Anfrage an den Server gesendet wird. Dies dient der Verringerung der Serveranfragen durch das Autocomplete. Der Defaultwert ist 300 Millisekunden.
* '''animated''':
Mit <code>animated</code> geben Sie an, ob mit einem animierten Übergang zur Anzeige der Suchergebnisse gewechselt wird oder diese unmittelbar angezeigt werden.
* '''placeholder''':
Mit <code>placeholder</code> geben Sie an, welcher Platzhalter im Eingabefeld der Suche angezeigt wird, wenn kein Text eingegeben wurde. Das Format, in dem Sie diesen Platzhalter angeben können, ist unter Unterstützung für mehrere Sprachen dokumentiert.

Dieses Control ist nur verfügbar, wenn das SearchModule verwendet wird.

===== zoom =====

Wenn Sie <code>zoom</code> angeben, werden mit + und – markierte Schalt­fächen angezeigt und/oder ein Schieberegler, mit deren Hilfe die Zoomstufe der Karte geändert werden kann. 
* <code>slider</code>: Dieser Wert bestimmt, ob ein Schieberegler zum Ver&auml;ndern der Zoomstufe angeizeigt wird oder nicht.
* <code>buttons</code>: Dieser Wert bestimmt, ob die mit + und - markierten Schaltfl&auml;chen angezeigt werden.
* <code>duration</code>: Die Dauer der Animation nach einem Klick auf + oder -

==== interactions ====

Hiermit steuern Sie, welche Interaktionen möglich sind.

{| class="wikitable"
!Wenn Sie … auf true setzen,
!aktivieren Sie …
|-
|<code>doubleClickZoom</code>
|Zoomen per Doppelklick
|-
|<code>dragPan</code>
|Verschieben der Karte durch Ziehen
|-
|<code>keyboardPan</code>
|Verschieben der Karte mit den Pfeiltasten
|-
|<code>keyboardZoom</code>
|Zoomen mit den Tasten »+« und »−«
|-
|<code>mouseWheelZoom</code>
|Zoomen mit dem Mausrad
|-
|<code>pinchZoom</code>
|Zoomen mit Hilfe einer Zwei-Finger-Geste
|}

Beispielkonfiguration:

 "interactions": {
 	"doubleClickZoom":	true,
 	"dragPan": 		true,
 	"keyboardPan":		true,
 	"keyboardZoom":		true,
 	"mouseWheelZoom":	true,
 	"pinchZoom":		true
 }

==== featurePopup ====

Mit der Option <code>featurePopup</code> steuern Sie, wie Popups angezeigt werden. Beispielkonfiguration:
 "featurePopup": {
 	"centerOnPopup":	true,
 	"offset":		[ 0, 10 ],
 	"positioning":		"bottom-center",
 	"iconSizedOffset":	[ 0, -1 ],
 	"animated":		true
 }

* <code>centerOnPopup</code>:
Mit <code>centerOnPopup</code> stellen Sie ein, ob die Ansicht der Karte nach Klick auf das Feature auf das Popup zentriert werden soll.

* <code>animated</code>:
Mit <code>animated</code> geben Sie an, ob des Popup mit einem animierten Übergang in die Mitte der Karte verschoben wird oder unmittelbar dort angezeigt wird.

* <code>offset</code>:
Mit <code>offset</code> geben Sie an, um wie weit von der (mit positioning gesteuerten) Ausgangs­position entfernt das Popup angezeigt wird.
Der erste der beiden angegebenen Werte ist der Offset in der Horizontalen (positive Werte stehen dabei für eine Position links von der Ausgangsposition), der zweite der Offset in der Vertikalen (positive Werte stehen  dabei für eine Position unterhalb der Ausgangsposition).
Die hier in Pixeln angegebenen Offsets werden zu den mittels <code>iconSizedOffset</code> angegebenen addiert.

* <code>iconSizedOffset</code>:
Die Option <code>iconSizedOffset</code> unterscheidet sich von offset nur darin, dass Sie die Offsets hier in Vielfachen der Ausdehnung der Positionsmarker-Grafik in der jeweiligen Richtung angeben.
Die hier angegebenen Offsets werden zu den mittels offset angegebenen addiert.

* <code>positioning</code>:
Mit <code>positioning</code> geben Sie an, wie der Marker relativ zur Lage des Features positioniert wird. Die möglichen Werte finden Sie unter relative Ausrichtung.

Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-FeaturePopupOptions FeaturePopup-Konfiguration] ist Teil der [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]

==== featureTooltip ====
Mit <code>featureTooltip</code> geben Sie an, wie der Tooltip relativ zur Lage des Features positioniert wird.

Beispiel:

 "featureTooltip": {
 	"positioning": "top-left",
  	"offset": [ 10, 20 ]
 }

* <code>positioning</code>:
Mit <code>positioning</code> geben Sie an, wie der Tooltip relativ zur Lage des Features positioniert wird. Die möglichen Werte finden Sie unter relative Ausrichtung.

* <code>offset</code>
Mit <code>offset</code> geben Sie an, um wie weit von der (mit positioning gesteuerten) Ausgangs­position entfernt das Popup angezeigt wird.
Der erste der beiden angegebenen Werte ist der Offset in der Horizontalen (positive Werte stehen dabei für eine Position links von der Ausgangsposition), der zweite der Offset in der Vertikalen (positive Werte stehen  dabei für eine Position unterhalb der Ausgangsposition).

Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-FeaturePopupOptions FeaturePopup-Konfiguration] ist Teil der [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]

==== marker ====

Mit <code>marker</code> geben Sie Einstellungen für den Marker vor. Momentan wird nur eine Stilangabe mittels <code>style</code> unterstützt.

==== clustering (verfügbar mit ClusteringModule) ====

Standardmäßig ist kein Clustering verfügbar. Wenn Sie dieses Thema interessiert, kontaktieren Sie uns bitte.

Das Clustering ist die Zusammenfassung von Icons, die so nah beieinander liegen, dass ihre Icons sich überlappen. Mit Hilfe des <code>clustering</code>-Objekts geben Sie an, wie Icons auf der Karte geclustert werden sollen. 

Der Wert <code>distance</code> gibt an, ab welcher Pixeldistanz zwei Icons zu einem Cluster zusammengefasst werden sollen. Ein geeigneter Wert ist der größte Icondurchmesser, der in den verwendeten Daten vorkommt.

Mit dem Parameter <code>style</code> können Sie mit Hilfe der [[#Stilangaben|Stilangaben]] einen Style für das Clustering angeben. Dieser sollte einerseits eine Icongrafik mit einer leeren Stelle für die Anzahl der geclusterten Icons enthalten. Die Position der leeren Stelle kann mit Hilfe der Stylingoptionen <code>offsetX</code> und <code>offsetY</code> des Textstyles angegeben werden. Außer der Icongrafik, sollte auch ein Linestyle vergeben werden, mit dem die Orientierungslinien zwischen Icon und tatsächlicher geographischer Position dargestellt werden.

Mit <code>algorithm</code> können Sie einstellen welcher Algorithmus für das Clustering verwendet werden soll. Default ist <code>simple</code>. Mögliche Werte sind:
{| class="wikitable"
|<code>raster</code>
|Orientiert die Cluster an einem Raster.
|-
|<code>simple</code>
|Wählt zufällige Icons als Clustermittelpunkt aus.
|-
|<code>hierarchical</code>
|Fasst Icons, die näher aneinander liegen zuerst zusammen. Rechenintensiv. <p style="color: red">Nicht geeignet falls BBOX-Layer verwendet werden.</p>
|-
|}

Sie können einzelne Layer in der [[#Angaben zum Clustering - "cluster"|entsprechenden Layerkonfiguration]] mit Hilfe der Option <code>cluster</code> ausschließen.

==== styling ====

Mit <code>styling</code>  nehmen Sie allgemeine Stileinstellungen vor. Sie können mit <code>defaultStyle</code> einen Standardstil definieren und mit Hilfe von <code>styleMap</code> verschiedene Stile definieren, die dann über einen von Ihnen vergebenen Namen ansprechbar sind.

Hier ein stark gekürztes Beispiel dafür, wie Sie <code>styling</code> verwenden können:

 "styling" : {
 	"defaultStyle": { … },
 	"styleMap":  {
 		"#bigCircle": { … }
 	}
 }

Die Auslassungszeichen stehen jeweils für [[#Stilangaben|Stilangaben]].

* <code>defaultStyle</code>:
Mit <code>defaultStyle</code> definieren Sie einen Standardstil.

* <code>styleMap</code>
Mit <code>styleMap</code> definieren Sie eine Stylemap, d. h. eine Zuordnung von Namen zu bestimmten [[#Stilangaben|Stilangaben]].

==== scaleIcons ====

Mit <code>scaleIcons</code> geben Sie an, um welchen Faktor Icons gegenüber ihrer Originalgröße vergrößert werden sollen. Dies ist eine globale Einstellung, die von spezifischen Einstellungen für bestimmte Icons überschrieben werden kann.

==== proxy ====

Mit dieser Einstellung wird ein globaler Proxy eingestellt. Weitere Informationen finden Sie unter [[#Proxies|Proxies]].

Eine typische Proxykonfiguration hat diese Form:

 "proxy": "ajaxproxy/ajaxproxy-koeln.php?csurl="

==== languageSettings ====

In diesem Bereich erfolgen Spracheinstellungen.

* <code>currentLanguage</code><br />Gibt die Sprache an, die von der Benutzerschnittstelle verwendet werden soll, sofern der Benutzer keine spezielle Sprache einstellt. Siehe hierzu auch [[#Angabe übersetzbarer Texte als Objekte|Angabe übersetzbarer Texte als Objekte]].
* <code>defaultLanguage</code><br />Gibt an, welche Standardsprache verwendet wird. Siehe hierzu auch [[#Angabe übersetzbarer Texte als Objekte|Angabe übersetzbarer Texte als Objekte]].
* <code>languageFile</code><br />Mit dieser Zeichenfolge wird der Pfad angegeben, unter dem die Datei mit den Übersetzungen der Texte der Benutzerschnittstelle auf dem Server zu finden ist. Relative Pfade beziehen sich auf das Verzeichnis, in dem sich die HTML-Datei befindet, die die Karte anzeigt.
* <code>availableLanguages</code><br />Mit diesem optionalen Array von Zeichenfolgen werden die verfügbaren Sprachen angegeben, diese erscheinen im Auswahlmenü in der angegebenen Reihenfolge. Fehlt diese Angabe, wird ein Array verwendet, das den Wert von <code>currentLanguage</code> enthält. Diesem folgt der Wert von <code>defaultLanguage</code> &ndash; sofern die beiden Werte verschieden sind.

Eine Beipielkonfiguration:

 "languageSettings": {
 	"currentLanguage":	"de",
 	"defaultLanguage":	"en",
 	"languageFile":		"files/l10n.json",
        "availableLanguages":   [ "de", "en", "pl" ]
 }

Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-L10NOptions Multilingualität-Konfiguration] ist Teil der [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]
 
==== view ====

Hiermit wird der anzuzeigende Bereich der Karte eingestellt.

* <code>center</code>:
Mit <code>center</code> wird der anfängliche Mittelpunkt der Karte als Ort angegeben. Zu den möglichen Werten für diesen Parameter siehe auch Ortsangaben. Beachten Sie, dass <code>fitExtent</code> diese Einstellung überschreibt.
* <code>zoom</code>:
Mit <code>zoom</code> wird die anfängliche Zoomstufe eingestellt, dabei bedeuten höhere Werte ein näheres Heranzoomen. Beachten Sie, dass <code>fitExtent</code> diese Einstellung überschreibt.
* <code>minZoom</code>
Mit <code>minZoom</code> wird die minimale Zoostufe eingestellt.
* <code>maxZoom</code>
Mit <code>maxZoom</code> wird die maximale Zoostufe eingestellt.
* <code>extent</code>
Mit <code>extent</code> wird der Bereich vorgegeben, in dem sich der Mittelpunkt der Karte befinden kann, siehe hierzu auch Ortsangaben.
* <code>fitExtent</code>
Mit <code>fitExtent</code> wird der anfänglich anzuzeigende Bereich der Karte angegeben. Hat dieser Parameter einen Wert, wird ein eventuell für <code>center</code> oder <code>zoom</code> angegebener Wert ignoriert. Zu den für diesen Parameter möglichen Werten siehe auch Ortsangaben.

Eine Beispielkonfiguration:
 "view": {
 	"center":	[ 6.958, 50.9413 ],
 	"zoom": 	15,
 	"minZoom":	12,
 	"maxZoom":	18,
 	"extent":	[ 6.45, 51.2, 7.6, 50.70 ]
 }
 
Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-g4uViewOptions View-Konfiguration] ist Teil der [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]

==== mobileLayout ====

Mit den Einstellungen in <code>mobileLayout</code> kann eingestellt werden in welchen F&auml;llen das mobile Layout eingeschaltet wird.
* <code>mediaQueries</code>: Dies ist ein Array, das verschiedene CSS-Media-Queries enthalten kann. Wenn eine dieser Media-Queries zutrifft, wird das mobile Layout aktiviert. Weitere Informationen finden Sie unter http://cssmediaqueries.com/what-are-css-media-queries.html
* <code>scaleIcons</code>: Wenn das mobile Layout aktiviert ist, wird das globale <code>scaleIcons</code> der Karte auf diesen Wert gesetzt.
* <code>animations</code>: Dieser Wert bestimmt, ob bei einem mobilen Layout Animationen aktiv sein sollen oder nicht.

Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MobileLayoutOptions mobileLayout-Konfiguration] ist Teil der [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]

==== loadingStrategy ====

Der Parameter <code>loadingStrategy</code> ist eine generelle Einstellung für alle Featurelayer. Setzen Sie ihn auf "ALL", werden alle verfügbaren POIs geladen.  Setzen Sie ihn auf "BBOX", wird nur ein Teil der POIs geladen. Welcher das ist, hängt vom angezeigten Bereich und der Auflösung ab.

==== interfaceProjection ====

Mittels <code>interfaceProjection</code> kann die von der Benutzerschnittstelle verwendete Projektion angegeben werden. Ist kein Wert angegeben, wird von "EPSG:4326" ausgegangen, was einer Angabe in dezimalen Längen- und Breitengraden entspricht.
Wenn eine von den Standardprojektionen ("EPSG:4326" und "EPSG:3587") abweichende Projektion angegeben werden soll, muss diese unter [#additionalProjections|additionalProjections] verf&uuml;gbar gemacht werden.

==== measurementProjection ====

Mittels <code>measurementProjection</code> kann die zum Messen von Strecken auf der Karte verwendete Projektion angegeben werden. Ist kein Wert angegeben, sind keine Messungen m&ouml;glich. Es ist sinnvoll hier eine Projektion anzugeben, die m&ouml;glichst genau auf die Region abgestimmt ist, in der die Messungen durchgef&uuml;hrt werden k&ouml;nnen. So ist die Projektion "EPSG:25832" z.B. gut geeignet f&uuml;r Messungen im n&ouml;rdlichen Mitteleuropa. 
Wenn eine von den Standardprojektionen ("EPSG:4326" und "EPSG:3587") abweichende Projektion angegeben werden soll, muss diese unter [#additionalProjections|additionalProjections] verf&uuml;gbar gemacht werden.

==== additionalProjections ====

Der Parameter <code>additionalProjections</code> enth&auml;lt ein Array in dem der Karte zus&auml;tzliche Projektionen zu Verf&uuml;gung gestellt werden k&ouml;nnen. Jede Projektion wird durch ein Objekt bestimmt, das die Parameter <code>code</code> und <code>definition</code> enth&auml;lt. Die Projektion kann dann in der Software &uuml;ber den angebenen Code identifiziert werden. Verwendbare Definitionen finden Sie auf der Seite http://epsg.io/ (Auswahlpunkt 'PROJ.4' unter 'Exports').

Beispiel:
 "additionalProjections": [
 	{
 		"code": "EPSG:25832",
 		"definition": "+proj=utm +zone=32 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs"
 	}
 ]

==== move ====

Die Einstellungen in <code>move</code> beeinflussen die automatischen Bewegungen auf der Karte (z.B. das Zoomen auf Suchergebnisse oder das Zentrieren des Popups). 

* <code>animationDuration</code>:
Dieser Wert bestimmt, wie viele Millisekunden die Animation dauert. Für Animationen, deren Endsichtbereich außerhalb des aktuellen Sichtbereiches liegt, wird dieser Wert verdoppelt.
* <code>bouncing</code>
Dieser Wert bestimmt, ob eine "hüpfende" Animation durchgeführt werden soll, wenn der Endsichtbereich der Animation außerhalb des aktuellen Sichtbereiches liegt.
* <code>pixelPadding</code>:
Mit <code>pixelPadding</code> wird der minimale Abstand zwischen den anzuzeigenden Daten und dem Kartenrand in Pixeln angegeben, nachdem die Animation abgeschlossen wurde.
* <code>meterMinSize</code>
Mit <code>meterMinSize</code> wird angegeben, wieviele Meter die Karte am Ende der Animation in x und y Richtung mindestens anzeigt.

Vollständige Parameterübersicht: [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MoveOptions Move-Konfiguration] ist Teil der [https://klausbenndorf.github.io/guide4you/typedef/index.html#static-typedef-MapConfig Karten-Konfiguration]

==URL-API==

Dieser Abschnitt enthält eine Übersicht über die von GUIDE4YOU unterstützten URL-Parameter. Nur verfügbar, wenn das URLAPIModule verwendet wird.

=== Generelle Parameter ===

Dieser Abschnitt listet Parameter für die Ausrichtung der Karte, die anzuzeigende Position und die Zoomstufe und die Sprache der Benutzerschnittstelle auf.

==== lang ====
Mit diesem Parameter wird die Sprache der Benutzerschnittstelle eingestellt. Die Sprachkürzel folgen ISO 639 bzw. DIN 2335:2014-07. Aktuell stehen »de« (Deutsch) und »en« (Englisch) zur Auswahl.

==== x & y (verfügbar ab v3.1.0) ====
Mit diesem Parameter wird die Startposition der Karte dezimal angegeben. Dabei stehen wie üblich positive (bzw. negative) lat-Werte für Positionen nördlich (bzw. südliche) des Äquators und positive (bzw. negative) lon-Werte für Positionen östlich (bzw. westlich) des Nullmeridians. Die Werte sind immer in der eingestellten [[#interfaceProjection|interfaceProjection]] anzugeben. 

==== lon & lat ====
Mit diesem Parameter wird der anfänglich in der Kartenmitte angezeigte Breitengrad bzw. Längengrad dezimal angegeben. Dabei stehen wie üblich positive (bzw. negative) lon-Werte für Positionen östlich (bzw. westlich) des Nullmeridians und positive (bzw. negative) lat-Werte für Positionen nördlich (bzw. südliche) des Äquators. Die Werte sind immer in Gradeinheiten anzugeben. Wenn x und y angegeben sind werden lon und lat ignoriert.

==== rot ====
Dieser Parameter ermöglicht, die Karte relativ zur Standardausrichtung zu drehen. Der Drehwinkel wird dezimal in Grad angegeben. Dabei stehen positive (bzw. negative) Werte für eine Drehung mit (bzw. entgegen) dem Uhrzeigersinn.

==== zoom ====
Mit diesem Parameter wird die anfängliche Zoomstufe angegeben. Dabei bedeuten höhere Werte ein näheres Heranzoomen.

=== Marker-Parameter ===
Wenn ein Marker angezeigt wird, erscheint er in der Mitte des anfänglich angezeigten Kartenausschnitts, es sei denn, die Position wird mit markLat und markLon abweichend gesetzt.
==== markText ====
Dieser Parameter gibt den im Marker-Popup anzuzeigenden Text an. Fehlt markText oder ist markText leer, hat der Marker kein Popup.
==== markPop ====
Dieser Parameter steuert die anfängliche Sichtbarkeit des Marker-Popups. Ist der Parameter auf true oder überhaupt nicht gesetzt, wird das Popup angezeigt, falls markText gesetzt ist, andernfalls nicht.
==== markx & marky (verfügbar ab v3.1.0) ====
Diese Parameter ermöglichen, den Marker anfänglich auf einem Breitengrad und einem Längengrad positionieren, der nicht in der Mitte des anfänglich angezeigten Kartenausschnitts liegen muss. Diese Werte werden genauso angegeben wie jene für [[#x & y (verfügbar ab v3.1.0)|x & y]]. Fehlt dieser Parameter wird kein Marker angezeigt.
==== markLon & markLat ====
Diese Parameter ermöglichen, den Marker anfänglich auf einem Breitengrad und einem Längengrad positionieren, der nicht in der Mitte des anfänglich angezeigten Kartenausschnitts liegen muss. Diese Werte werden genauso angegeben wie jene für [[#lon & lat|lon & lat]]. Fehlt dieser Parameter wird kein Marker angezeigt. Wenn markx und marky angegeben sind werden markLon und markLat ignoriert.

=== Layer-Parameter ===
==== visLay ====
Dieser Parameter gibt die sichtbaren Layer in Form einer kommagetrennten Liste von Layer-IDs an (die Kommata erscheinen normalerweise in URL-kodierter Form, also als »%21«). Fehlt dieser Parameter, werden die Einstellungen aus der Konfigurationsdatei verwendet.
==== avaLay ====
Dieser Parameter gibt die in der Benutzerschnittstelle als verfügbar aufzulistenden Layer in Form einer kommagetrennten Liste von Layer-IDs an (die Kommata erscheinen normalerweise in URL-kodierter Form, das ist als »%21«). Fehlt dieser Fehlt dieser Parameter, werden die Einstellungen aus der Konfigurationsdatei verwendet.
==== queryLayer-Parameter (dblay, pois, etc) ====
Siehe [[#Angaben zum Api-Schlüssel (nur für queryLayer)|Angaben zum Api-Schlüssel (nur für queryLayer)]]

=== Konfigurationsdatei-Parameter ===
==== conf ====
Mit diesem Parameter kann eine zu den Standardeinstellungen alternative Client-Konfigurationsdatei angegeben werden.
==== layConf ====
Mit diesem Parameter kann eine zu den Standardeinstellungen alternative Layer-Konfigurationsdatei angegeben werden.

=== Spezielle Parameter ===
==== clsBtn ====
In der Mobilversion kann über diesen Parameter ein Schließen-Button angezeigt werden. Dieser funktioniert nur, wenn der Client aus der Seite heraus geöffnet wurde (mit 
window.open oder target=“_blank“).

==JavaScript-API==

 LayerObject: {
 	id: string/int,
 	name: string,
 	style: styleConfObject,
 	visible: bool,
 	source: {
 		type: string (zur Zeit lediglich: "KML"),
 		url: string,
 		useProxy: bool,
 		...
 	},
 	...
 }

Alle Parameter sind optional. Es können alle Parameter angegeben werden, die auch in der Konfiguration für FeatureLayer angegeben werden können.
 
 LayerObjectWithFeatures: {
 	id: string/int,
 	name: string,
 	style: styleConfObject,
 	visible: bool,
 	source: {
 		features: Array<FeatureObject>
 		...
 	},
 	...
 }

Alle Parameter sind optional. Es können alle Parameter angegeben werden, die auch in der Konfiguration für FeatureLayer angegeben werden können.

 FeatureObject: { id: string/int, name: string, description: string, geometryWKT: WKTString }


===Feature Manipulation===

They all cancel each other.


 map.get("api").drawFeature(opt_options) -&gt; [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise Promise] (ol.Feature)

Invokes drawing a feature. Passes the drawn Feature. Style of drawing is settable with config and/or opt_options.
Options: "type", "style"


 map.get("api").selectFeature(opt_options) -&gt; [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise Promise] (ol.Feature)

Invokes selecting a feature. Passes the selected Feature.


 map.get("api").modifyFeature(feature_s, opt_options)

Invokes modifying a feature. The parameter feature_s might be a single feature, an array or an ol.Collection of features. Does not end by itself, modifies the passed features directly.


 map.get("api").cancelFeatureManipulation()

Cancel one of the functions above.


Deleting a feature can be done with removing it from a layer ...

===Layers===


 map.get("api").addBaseLayer(layerObject: LayerObject) -&gt; ol.layer.Tile

Erzeugt einen ol-tile-layer. Wird automatisch der Karte hinzugefügt & muss sichtbar gemacht werden.
Ein leeres Objekt erzeugt einen leeren neuen Layer. Wird eine Source mit url angegeben, wird dieser layer geladen, sobald er sichtbar gemacht wird.


 map.get("api").addFeatureLayer(layerObject: LayerObjectWithFeatures) -&gt; ol.layer.Vector

Erzeugt einen ol-vector-layer. Wird automatisch der Karte hinzugefügt & muss sichtbar gemacht werden.
Ein leeres Objekt erzeugt einen leeren neuen Layer. Wird eine Source mit url angegeben, wird dieser layer geladen, sobald er sichtbar gemacht wird.


 map.get("api").loadLayerFromServer(layerOptions: LayerObject) -&gt; Promise (ol.layer.Vector)

lädt einen Layer vom Server. Der Parameter source muss enthalten sein und das Objekt muss dann wiederrum eine url enthalten. Wird automatisch der Karte hinzugefügt. Wrap für createLayerFromObject.


 map.removeLayer(layer: ol.layer.Vector)

Removes first occurance of layer from the map.


 map.addLayer(layer: ol.layer.Vector)

Adds the layer to the map


Einfügen, entfernen von Features in Layer mit den ol-Methoden:

 layer.getSource().addFeature(feature: ol.Feature)

 layer.getSource().removeFeature(feature: ol.Feature)

===Styling Schnittstelle===

 map.get("styling").styleLayer(layer: ol.layer.Vector, style: styleObject)

 map.get("styling").styleCollection(collection: ol.layer.Vector, style: styleObject)

 map.get("styling").styleFeature(feature: ol.Feature, style: styleObject)


===Move Schnittstelle===

the animated option is only available if the map was build with the animation option set to true.


 map.get("move").toPoint(point: ol.Coordinate, animated: bool)

Bewegt die Karte ohne zu Zoomen zum gegebenen Punkt.


 map.get("move").toExtent(extent: ol.Extent, animated: bool)

Bewegt die Karte ohne zu Zoomen zum Zentrum des angebenen Ausschnittes.


 map.get("move").zoomToPoint(point: ol.Coordinate, animated: bool)

Bewegt und Zoomt die Karte zu dem angebenen Punkt, dabei werden die konfigurierten Werte für das Padding und den minimal anzuzeigenden Abschnitte eingehalten.


 map.get("move").zoomToExtent(extent: ol.Extent, animated: bool)

Bewegt und Zoomt die Karte zu dem angebenen Ausschnitt, dabei werden die konfigurierten Werte für das Padding und den minimal anzuzeigenden Abschnitte eingehalten.

===Karten- und Layerkonfigurationen auslesen und updaten===

Mit <code>map.get("config") -&gt; Object</code> kann die Kartenkonfiguration ausgelesen und mit <code>map.set("config", newConfig: Object)</code> upgedated werden.

Mit <code>map.get("layerConfig") -&gt; Object</code> kann die Layerkonfiguration ausgelesen und mit <code>map.set("layerConfig", newConfig: Object)</code> upgedated werden.

===Example===

 var api = myMap.get("api"); 
 var layer = api.createLayerFromObject({ title: "Neuer Layer", visible: true }); 
 myMap.addLayer(layer);
 api.drawFeature().done(function (feature) { layer.getSource().addFeature(feature); });
 // -> zeichne ein Feature ein.
 api.selectFeature().done(function (feature) { myMap.get("move").toPoint(feature.getGeometry().getCoordinates()); });
 // -> wähle ein Feature aus 
 api.selectFeature().done(function (feature) { console.log(feature.getGeometry().getCoordinates()); })
 // -> wähle ein Feature aus

 [[Kategorie:G4U]][[Kategorie:Hilfe]][[Kategorie:Produkte]]
