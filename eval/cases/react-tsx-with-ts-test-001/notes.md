Generalized from repeated Tamagotchi 2.10.1 findings. A colocated `.test.ts` file is a valid
companion for a `.tsx` component when the test does not contain JSX. Companion matching should
use the component stem and test suffix rather than requiring the same source extension.
