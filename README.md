# Wave Effect in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/WaveEffect?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A water wave that rises as you move the slider, while the clock above it counts down. There's a turtle in the water too; tap it when you find it.

<img src="docs/preview.webp" width="280" alt="Wave rising as the slider moves">

## How it works

- The wave is a `Path` built from a sine function, one point per pixel.
- `rememberInfiniteTransition` shifts the phase from 0° to 360° to keep the wave moving.
- `Brush.verticalGradient` fills the water.

## Use it

The Gradle wrapper and version catalog aren't in this repository, so it doesn't build as cloned. Copy the composables from [`MainActivity.kt`](app/src/main/java/com/example/waveeffect/MainActivity.kt) into a Compose project instead.

## License

[MIT](LICENSE)
