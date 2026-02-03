# The Mandelbrot Package

This is a LaTeX package to render the Mandelbrot set using `expl3`.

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
