# The Mandelbrot Package

The mandelbrot package allows you to draw the Mandelbrot set directly in your documents using expl3 for calculations. It renders the fractal using colored rules (pixels).

## Usage
```latex
\usepackage{mandelbrot}
\MandelbrotSetup{
  x-min=-2.0, x-max=0.5,
  y-min=-1.2, y-max=1.2,
  step=0.05,
  max-iterations=20,
  color-start=black,
  color-end=white
}
\DrawMandelbrot
```

## License
LaTeX Project Public License (LPPL) version 1.3c or later.
