# Flight partner buttons

- Restored the single selected-offer action (`Билет на 1 человека`) on each Aviasales result card for group searches.
- Moved the two general-search actions to the end of the Aviasales results: Aviasales and Tutu.ru.
- Kept Aviasales general search parameterized with origin/destination IATA codes, outbound/return dates, and passenger composition.
- Kept Tutu.ru on its tracked affiliate destination. Tutu's publicly documented partner material describes a search-form widget and affiliate deeplinks, but does not document URL parameters for pre-filling flight route, dates, and passenger counts; the UI now says so rather than implying that the fields will be populated.
