# DOOM-NET

A fan-made **Avengers: Doomsday** personality quiz. A small machine learning classifier trains live in your browser, then uses your answers to tell you which Doomsday survivor you are.

**Live demo:** https://eya-lachhab.github.io/doom-net/

## How the classifier works

In plain terms:

1. **Six traits.** Every answer adds points to six traits: Intellect, Might, Mysticism, Order, Chaos and Heart.
2. **Six archetypes.** Each archetype (Latverian Loyalist, Resistance Architect, Variant Runner, Sorcerer Adept, Street-Level Brawler, Latverian Double Agent) has an ideal trait profile.
3. **Training on page load.** The page generates 1,800 noisy example profiles around those ideals and trains a softmax classifier on them with gradient descent. The loss curve you see is real. It also tests itself on 600 unseen examples and shows the accuracy.
4. **Your result.** Your 8 answers become a trait profile. The trained model turns that profile into a probability for each archetype, and the highest one is your result.

```mermaid
flowchart TD
    A[Page loads] --> B[Generate synthetic training data<br/>noisy samples around each archetype]
    B --> C[Train softmax classifier<br/>gradient descent, 220 epochs]
    C --> D[Test on held-out data<br/>show accuracy]
    D --> E[You answer 8 questions]
    E --> F[Answers add points to<br/>6 traits]
    F --> G[Normalize into a<br/>trait vector]
    G --> H[Model outputs a probability<br/>for each archetype]
    H --> I[Top probability = your archetype<br/>plus survival odds and radar chart]
```

### What it is and isn't

- It's a single-layer model (softmax regression), written in plain JavaScript with no libraries.
- The training data is synthetic, built from hand-written archetype profiles. It does not learn from real users.
- Everything runs client-side, so there's no server and no data collected.

## Run it

Open `index.html` in a browser, or host it on GitHub Pages:

1. Upload `index.html` and `README.md` to a public repo.
2. Settings > Pages > Deploy from a branch > `main` > `/ (root)`.

## Disclaimer

Unofficial fan-made project. Not affiliated with or endorsed by Marvel or Disney. Marvel characters and titles belong to their owners.
