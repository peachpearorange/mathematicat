# The MathematiCat Math Game

A browser game where you write proofs for olympiad problems and a cartoon cat
grades them.

**Play it: https://peachpearorange.github.io/mathematicat/**

An AI model does the grading. It accepts any valid proof, even one that looks
nothing like the reference solution. If your proof has a mistake, the cat tells
you where it is but not how to fix it. If you get stuck, press "Show key idea".

There are 1000 problems, grouped by source and ordered roughly from easiest to
hardest: warm-ups, then national and regional olympiads, then the IMO. There are
no geometry problems, because the page can't show diagrams. Your progress is
saved in your browser.

## Credits

Problems and solution sketches come from two openly licensed collections, both
reformatted for this page:

- [MathNet](https://mathnet.mit.edu/) (Alshammari et al.), used under CC BY 4.0
- [OlympiadBench](https://huggingface.co/datasets/Hothan/OlympiadBench), used
  under Apache 2.0

The warm-ups are original. Grading runs on [OpenRouter](https://openrouter.ai/).
