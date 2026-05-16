# Enflux Integration Notes

This branch documents how the X "For You" algorithm components in this repo
are integrated into the [Enflux](https://github.com/s-fx-com/enflux) content
recommendation engine.

## Mapping

| X algorithm component                          | Enflux module                                                     |
| ---------------------------------------------- | ----------------------------------------------------------------- |
| `home-mixer/scorers/weighted_scorer.rs`        | `apps/api/src/services/recommendations/scorers.ts::WeightedScorer` |
| `home-mixer/scorers/author_diversity_scorer.rs`| `apps/api/src/services/recommendations/scorers.ts::AuthorDiversityScorer` |
| `home-mixer/scorers/oon_scorer.rs`             | `apps/api/src/services/recommendations/scorers.ts::OONScorer`     |
| `home-mixer/filters/*.rs`                      | `apps/api/src/services/recommendations/filters.ts`                |
| `home-mixer/sources/thunder_source.rs`         | `apps/api/src/services/recommendations/sources.ts::ThunderSource` |
| `home-mixer/sources/phoenix_source.rs`         | `apps/api/src/services/recommendations/sources.ts::PhoenixSource` |
| `home-mixer/sources/who_to_follow_source.rs`   | `apps/api/src/services/recommendations/sources.ts::WhoToFollowSource` |
| `home-mixer/sources/prompts_source.rs`         | `apps/api/src/services/recommendations/sources.ts::PromptsSource` |
| `phoenix/recsys_model.py` (multi-action head)  | `apps/api/src/services/recommendations/phoenix.ts::HistoryPriorScorer` (lite) and `GrokPhoenixScorer` (LLM-backed) |
| `candidate-pipeline/`                          | `apps/api/src/services/recommendations/home-mixer.ts::HomeMixer`  |

## API surface

`POST /api/recommendations` — runs the full mixer pipeline for a workspace and
returns ranked content candidates (post ideas, hashtags, time slots, who to
follow). `GET /api/recommendations/explain` documents the pipeline stages and
weights.

## Key adaptations

1. **Candidates are content ideas, not posts.** The X candidate space (tweets)
   is replaced by a heterogeneous candidate set: a workspace's own published
   posts (in-network via Thunder), AI-generated topic/hashtag suggestions
   (out-of-network via Phoenix), recurring prompt templates, optimal posting
   time slots, and audience expansion targets (who-to-follow).
2. **HistoryPriorScorer instead of a Grok transformer.** Production Phoenix
   uses a Grok-based transformer; on Cloudflare Workers we default to an
   empirical-prior scorer derived from `analytics_cache` + `post_results`
   data. A `GrokPhoenixScorer` is wired in for callers with an xAI key.
3. **Same weighted-score formulation.** The final score is still
   `Σ (weight_i × P(action_i))` with the same sign conventions: positive
   weights for favorites/replies/reposts/clicks/shares; large negative
   weights for not-interested/mute/block/report. Author diversity decay and
   OON downweight factor apply identically.
4. **Candidate isolation.** Same Key Design Decision #2 — each candidate is
   scored independently so the ranking is consistent and cacheable.
