# ECO346 Lab Exam: Uswah Zahid, FA24-BED-076 (W2, D1)

## W2: Robinson projection
![Equal Earth and Robinson](figures/fig1_equal_earth_vs_robinson.svg)

Africa: 19.2% (Equal Earth 22.2%). Europe: 20.7% (17.1%). Equatorial Guinea area ratio, Robinson / Equal Earth: 0.82.

My prediction held: Africa's share fell, Europe's rose, and Equatorial Guinea shrank (ratio 0.82). The effect is milder than Web Mercator (Africa 10.2%, Europe 31.1%), but Europe now appears larger than Africa. Robinson is a compromise projection: it balances shape and area distortion without preserving area, enlarging high latitudes. For a choropleth, where area carries visual weight, equal-area Equal Earth is better.

## D1: Domestic remittances
![Foreign and domestic remittances](figures/fig2_foreign_vs_domestic.svg)

Fisher-Jenks upper breaks: 4.3%, 12.3%, 25.0%, 40.4%, 65.1%. Districts at exactly zero: 27. Karachi Central: 1.4%, class 1.

My prediction held: Karachi Central stays in the lowest class (1.4%) and zero districts fell from 43 to 27. Domestic receipt reaches much higher values (65.1% against 37.7%). Fisher-Jenks recalculates breaks for each variable, so the same colour means different shares on the two maps. Class 1 ends at 4.3% here but 2.7% for foreign remittances; colours cannot be compared without reading each legend.
