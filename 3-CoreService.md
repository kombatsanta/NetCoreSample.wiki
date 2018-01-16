* Förmedlar data mellan CoreRepository och vad man nu har för överliggande applikation (i detta fall CoreWebAPI)
  * Innehåller alltså metoder för att hämta, manipulera och spara data mot databaslaget i CoreRepository
* Håller överliggande applikation ”ren” med minimal kod
* Returnerar ”vymodeller” från CoreDataContract
  * T.ex join från flera tabeller -> modell i DataContract med data överliggande app behöver
