# About

- Date: 2020-02-25
- Author: Jim Kring
- Discussion: [Here](https://github.com/JKISoftware/JKI-EasyXML/issues/6)

# Background

EasyXML does not do any treatment of string data when writing to or reading from XML, which means that it's not necessarily UTF-8 encoded when there are special characters like the degrees character ("°") in "°C". This causes problems for some XML parsers (e.g. Excel) when these special characters are found in the data. It would be good if EasyXML would do proper UTF-8 encoding.

# Proposal

Use the primitive LabVIEW string to UTF-8 conversion functions, shown below, to UTF-8 encode/decode the data.

![image](https://user-images.githubusercontent.com/381432/75268493-693fc600-57ac-11ea-8510-95a7193f1905.png)

![image](https://user-images.githubusercontent.com/381432/75268241-1ebe4980-57ac-11ea-945e-0f8fa13d7584.png)

These functions could be called inside of "Easy Generate XML" and "Easy Parse XML" to handle the encoding and decoding of UTF-8 data.

We would add a new input to "Easy Generate XML" called "Encoding" and if the value is "UTF-8" then we would encode the data as such (question: should we default to UTF-8? would that hurt anyone's existing code that relied on the old behavior?)

![image](https://user-images.githubusercontent.com/381432/75270409-5da1ce80-57af-11ea-8875-e96d6a6f6de2.png)

We would add some smarts inside of "Easy Parse XML" to check for the encoding inside of the root "<?xml ?>" tag (e.g. "<?xml version="1.0" encoding="UTF-8"?">

![image](https://user-images.githubusercontent.com/381432/75270718-def96100-57af-11ea-8549-0fdb18939bc3.png)

# Open Questions

- Should the new Encoding input on "Easy Generate XML" default to "UTF-8"? would that hurt anyone's existing code that relied on the old behavior?)

[Please discuss here](https://github.com/JKISoftware/JKI-EasyXML/issues/6)
