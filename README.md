# AI Content Marketing using UGC Ads

**Future Interns | Prompt Engineering Task 2 (2026)**

A reusable prompt system that turns people's real worries into short, honest UGC-style ads.

![Six Instagram slides answering four common parlour worries](instagram-post/preview.png)

## Business chosen

**Curl Craze Beauty Parlour, Moje Aali, Lohegaon, Pune.** It is a real local parlour, owned by
Shivani's aunt and featured with permission. The ads are for its Ultimate Beauty Package (₹1,999).

## The problem these ads solve

Many girls want to visit a parlour but feel nervous first. Will my hair be cut too short? Will my
eyebrows come out right? Is the facial safe? Will waxing hurt? Most parlour ads talk about offers
and never answer these questions.

## The content pack

| Item | What's inside |
|---|---|
| [Hooks](curl-craze-ads/hooks.md) | 12 hooks for 4 worries, with the best 4 selected |
| [Ad scripts](curl-craze-ads/scripts.md) | 4 Reel scripts, plus Story, YouTube Short and paid ad versions |
| [CTAs and captions](curl-craze-ads/ctas-and-captions.md) | 5 CTAs and 4 ready captions |
| [Cartoon video ad](instagram-post/curl-craze-cartoon-ad.mp4) | 54-second vertical Reel with two characters, voices and music |
| [Instagram slides](instagram-post/) | 6 slides, ready to post |

## Prompt logic

```mermaid
flowchart LR
    A[Real worries] --> B[Brand brief]
    B --> C[Master prompt]
    C --> D[Hooks]
    D --> E[Scripts: problem, solution, CTA]
    E --> F[Honesty review]
    F --> G[Platform versions]
```

| Step | Prompt |
|---|---|
| 1 | [Brand brief](prompts/05-brand-brief.md) |
| 2 | [Master prompt](prompts/01-master-prompt.md) |
| 3 | [Hook prompt](prompts/02-hook-prompt.md) |
| 4 | [Script and review prompts](prompts/03-script-prompt.md) |
| 5 | [Platform and tone prompt](prompts/04-platform-prompt.md) |

## Honest UGC

UGC works because it feels real, so these ads follow three rules:

- **No fake reviews.** In the scripts, the speaker says a relative owns the parlour. In the cartoon, the
  customer is imaginary, only asks questions, and the last scene says so.
- **Every ad is labelled "Ad".** Indian advertising guidelines ask for a label when someone promotes
  a relative's business.
- **No impossible promises.** Waxing can hurt a little, and nobody can guarantee a risk-free facial.

General skin advice is listed with its sources in the [brief](curl-craze-ads/brief.md).

## Use it for another brand

1. Ask real customers what worries them before buying.
2. Fill in the [brand brief](prompts/05-brand-brief.md).
3. Run the prompts in order, then read each script aloud before filming.

## Who did what

**Shivani** chose the business, the package and the four worries. **Claude** wrote the prompts,
hooks, scripts and captions from them, and made the slides and the cartoon video. The voices are
computer-generated.
