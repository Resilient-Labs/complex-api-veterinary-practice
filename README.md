# Veterinary Practice — Pet Medication Lookup

🌐 **Live Demo:** https://kinzarehman.github.io/complex-api-veterinary-practice/

## What I built

A front-end app for a veterinary practice that chains two public data sources together to look up medication information for a pet breed.

## How it works

1. Type a pet breed and click Submit.
2. The app first queries the City of Bloomington open-data animal records for that breed.
3. It then uses the breed from that result to query the FDA Animal & Veterinary adverse-event API, and shows the FDA disclaimer, the animal's gender, and the drug manufacturer's name and registration number for the matching record.

So the breed you enter in the first API becomes the search term for the second API.

## Limits

- Search is keyword-sensitive, and results depend on matching records existing in both datasets.

## View
<p align="center">
  <img src="images/land.png" alt="Fruits" width = "80%" height="400">
  <img src="images/submit.png" alt="Loading" width = "80%" height="400">
</p>

## Limits 
-Key word sensitive search 

## Built With

- HTML5
- CSS3
- Vanilla JavaScript

## Local Preview

Open `index.html` using the VS Code Live Server extension or open the file directly in your browser.

## Before Publishing

This is an opensource APi, test and read the documentation.
