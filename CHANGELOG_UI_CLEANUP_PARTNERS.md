# UI cleanup and partner handoffs

- Tutu is shown after the user submits the flight search, in the results area beside Aviasales, rather than as a separate pre-search button.
- Tutu receives the submitted origin, destination, dates and passenger counts as query hints. The provider may ignore unsupported URL parameters; confirm behavior in a real Tutu session.
- Ostrovok and Yandex hotel actions use the same search form and equivalent descriptions for destination, stay dates and guest counts.
- Package-tour modal keeps one button per provider (Level.Travel and Travelata). Removed the redundant copy-parameters button. Travelata opens the existing Travelpayouts affiliate link.
- Live tour availability is not checked because no approved tour API/feed is connected.
