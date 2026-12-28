# AI-Assisted Sketch Refinement and AI Judge

Materials for the paper "From Representation to Evaluation: Examining
AI-Assisted Sketch Refinement and Downstream Creativity Judgments."

## Contents

| Folder | Description |
|---|---|
| `ai_judge/code/` | Notebooks used to generate the AI judge ratings |
| `ai_judge/data/` | Text descriptions and expert ratings used as in-context examples |
| `ai_judge/output/` | AI judge ratings (468 ratings) |
| `refinement/code/` | Notebooks used to refine 26 original milk frother sketches into AI-refined milk frother sketches |
| `refinement/refined sketches/` | 26 AI-refined milk frother sketches |

## Sketch refinement

- Model: gpt-image-1
- Date: October 13, 2025
- Each sketch was generated once, without regeneration or selection.

## AI judge

- Model: o3 (o3-2025-04-16), accessed through the OpenAI API
- Date: August 24, 2026
- Input: nine in-context examples (text descriptions with expert ratings),
  and the target sketch with its text description
- Runs: three independent runs per sketch and dimension
- The configuration follows Edwards et al. (2026), Journal of Mechanical Design, 148(7), 071704.

## Data source

The original sketches are from Starkey et al. (2016), Design Studies, 47,
47-72. The expert ratings are from Miller et al. (2021), Journal of
Mechanical Design, 143(3), 031404.

## Citation

Citation information will be added after publication.
