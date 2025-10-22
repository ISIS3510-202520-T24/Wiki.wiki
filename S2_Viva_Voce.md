# Analytics Pipeline (AP)
<img walt="Analytics Pipeline" src="https://github.com/user-attachments/assets/e53715b7-e846-4353-aacd-c5c8e4e75253" />

## Source Layer
With the exception of integration with a Holidays API and the phone's Calendar app, the entirety of the data we make us off comes from AceUp itself: user inputs, interactions, etc.

## Ingestion Layer
AceUp's data is ingested with the help of Firebase and its available tools.

## Storage Layer
Firestore databases store our app's data.

## Processing Layer
For processing the data stored in Firestore in order to present it, we make use of two tools:

### Google BigQuery
Google tool where the analytics processing for the dashboards occurs.

### Google Cloud Functions
Cloud Functions are implemented in relation to results from data analysis that result in notifications or in-app displays. This data analysis makes use of the information already stored in the Firestore database.

## Presentation Layer
As for presentation, we deliver the results of the pipeline through two distinct platforms.

### Looker Studio
The information previously processed through BigQuery gets displayed on Looker Studio dashboards.

### AceUp App
Results that are meant to be used to give our users insightful feedback are displayed directly by our app—be it in the form of notifications or in-app displays.