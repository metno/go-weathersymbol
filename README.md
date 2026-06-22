# go-weathersymbol

Go library for working with MET Norway weather symbols.

Provides a `WeatherSymbol` type that encodes weather conditions (clear sky, rain, snow, fog, thunder, etc.) along with day/night sun state. Symbols can be constructed from numeric values, queried for human-readable descriptions and string identifiers, and have their precipitation phase adjusted based on temperature.

You can find images for these symbols in [the weathericons repository](https://github.com/metno/weathericons).

## Usage

```go
import "github.com/metno/go-weathersymbol"

sym := weathersymbol.RainShowers.WithSun(weathersymbol.Down)
fmt.Println(sym.Identifier()) // "rainshowers_night"

sym = sym.WithCorrectedTemperature(-1.0)
fmt.Println(sym.Identifier()) // "snowshowers_night"
```

## Install

```sh
go get github.com/metno/go-weathersymbol
```
