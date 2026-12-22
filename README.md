# ECO346 Lab Exam: Uswah Zahid, FA24-BED-076 (W2, D1)

## W2: Robinson projection
![Equal Earth and Robinson](figures/fig1_equal_earth_vs_robinson.svg)

Africa: 19.2% (Equal Earth 22.2%). Europe: 20.7% (17.1%). Equatorial Guinea area ratio, Robinson / Equal Earth: 0.82.

I expected Equatorial Guinea to appear slightly larger, but I was wrong: its Robinson area was 0.82 of its Equal Earth area. Africa's share fell from 22.2% to 19.2%, while Europe's rose from 17.1% to 20.7%. The Chapter 7 idea is projection distortion. Robinson is a compromise projection, not equal-area: it shrinks areas near the equator and enlarges high latitudes. Equal Earth preserves relative areas, so it is better for choropleth maps.

## D1: Domestic remittances
![Foreign and domestic remittances](figures/fig2_foreign_vs_domestic.svg)

Fisher-Jenks upper breaks: 4.3%, 12.3%, 25.0%, 40.4%, 65.1%. Districts at exactly zero: 27. Karachi Central: 1.4%, class 1.

I expected domestic transfers to be more common than foreign ones in Karachi Central, and this was right: 1.4% against 0.7%. Both are still in class 1. Zero districts fell from 43 to 27. The Chapter 7 idea is classification: Fisher-Jenks sets new breaks for each variable. Class 1 ends at 4.3% for domestic but 2.7% for foreign remittances, so the same color means different shares and each legend must be read.
