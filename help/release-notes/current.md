---
title: Note sulla versione per Cloud Manager 2026.12.0
description: Scopri la versione di Cloud Manager 2026.12.0 in Adobe Managed Services.
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 11%
---

# Note sulla versione 2026.12.0 di Cloud Manager in Adobe Managed Services {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Scopri la versione di [!UICONTROL Cloud Manager] 2026.12.0 in Adobe Managed Services.

Consulta anche le [note sulla versione corrente di Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/it/docs/experience-manager-cloud-service/content/release-notes/home).

## Date di pubblicazione {#release-date}

La data di rilascio per [!UICONTROL Cloud Manager] 2026.12.0 è giovedì 3 dicembre 2026.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

La prossima versione pianificata è giovedì 21 gennaio 2027.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## Nuove funzioni {#new-features}

Non sono presenti nuove funzioni nella versione di Cloud Manager di questo mese.


## Programmi Beta {#beta-program}

Al momento non sono disponibili opportunità per programmi beta.

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## Correzioni di bug {#bug-fixes}

* L’arresto di una distribuzione di produzione pianificata ha restituito un errore. L’annullamento di una distribuzione di produzione al passaggio Pianificazione non è riuscito con un errore HTTP 500 perché il comando Annulla è stato interpretato in modo errato internamente. L’arresto di una distribuzione di produzione pianificata ora funziona correttamente. (CMGR-82228)
* I dettagli di esecuzione della pipeline non si sono aperti oltre la prima pagina di risultati. Apertura dei dettagli di esecuzione per una pipeline che non si trovava nella pagina corrente reindirizzata in modo errato e non caricata. La pipeline selezionata viene ora caricata e i dettagli di esecuzione si aprono in modo affidabile, indipendentemente dal numero di pipeline di un programma. (CMGR-82574)
* Push Git superiori a 1 MB non riusciti tramite il proxy Git. Un push Git con pacchetto superiore a circa 1 MB non è riuscito perché un’intestazione HTTP è stata inoltrata in modo errato a monte. Gli push di grandi dimensioni ora vengono completati correttamente tramite il proxy Git di Cloud Manager. (CMGR-82704)
* Gli errori relativi al nome del token di accesso non venivano visualizzati durante la creazione o la ridenominazione dei token. Durante la creazione o la ridenominazione di un token di accesso all’archivio, non venivano visualizzati errori quali un nome già in uso o un nome riservato nell’interfaccia utente, lasciando gli utenti senza feedback. Questi messaggi di convalida vengono ora visualizzati correttamente. (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


