# household-usage

Typical, low, high and average household energy use by country, from official sources. Context for
guidance, never a tariff and never an input to a bill. One file for each source and reference year,
`<source>/<period>.json`, in the style of the `income` branch.

Each row names the energy (`electricity`, `gas`, `heating-oil`), the level (`low`, `typical`, `high`,
`mean`, `profile`), the unit and what it is per (`household-year`, `household-month`). A reader must
show the level and never mix a mean with a typical value. There is no validator yet: the format is a
proposal (utility-tariffs issue 1295). Every file carries its source link, credit and licence. A
licence marked `to-confirm` has not been read on the source page.

`eurostat-derived` is calculated by us from two Eurostat tables. It is a mean, includes electric
heating, and its gas figure is spread over all households.

`quality` on a file: absent means the figure comes from the publishing body itself. `secondary` means a
compilation we could not check against the original, used only where no official figure was found.
Show it as an estimate and never beside an official figure as if it were the same kind of number.
