Welkom op de D66 Data API documentatie.

De bedoeling van dit project is om verkiezingsuitslagen centraal te verzamelen en te delen middels een API. Dit project is tijdens de eerste D66 Hackathon in Amersfoort gebouwd door Jelmer Schreuder en Bram Fokke van D66 Utrecht.

## Roadmap

De eerste doelstelling is om tot een minimum viable product te komen waar afdelingen wat aan hebben. Een website waar afdelingen hun verkiezingsuitslagen kunnen uploaden. Lokkertje zijn de visualisaties die te vinden zijn in D66-Adata-API-Client. De bedoeling is dat er daar nog meer van bij komen.

TO DO:

* Web applicatie ergens hosten
* Standaard Excel maken om gegevens in te plakken
* Import voor standaard Excel
* Bootstrap template oid om applicatie heen zodat het er niet zo Lycos uit ziet

DONE:

* Datamodel
* CSV Upload
* API:
  + ListElections()
  + GetElection(key)
  + GetRegions(key)