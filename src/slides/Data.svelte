<script lang="ts">
    import Slide from "../components/Slide.svelte";
    import Comparisons from "../components/Comparisons.svelte";
    import TapSignal from "../components/TapSignal.svelte";
    import InsetPlot from "../components/InsetPlot.svelte";
    import Cite from "../components/Cite.svelte";
    import { refs } from "../refs";

    // the notebook's figures (RiseTogether-analysis/explore/s05_plots_for_talk.ipynb), in public/
    const img = (name: string) => `${import.meta.env.BASE_URL}images/${name}`;

    // the by-condition insets (1020 × 900), without their titles and y-axis labels
    const behCrop = { x: 90, y: 140, w: 910, h: 730 };
    const eegCrop = { x: 70, y: 140, w: 930, h: 730 };
</script>

<Slide
    title="Behavioural coupling"
    prompt="plot input-coupling"
    class="split result beh"
>
    <div class="explain">
        <p class="definition">
            <strong>coupling</strong>: how closely one player's actions follow
            another's
        </p>
        <TapSignal />
    </div>

    <!-- step 1: the plot; step 2: own team by condition, called out -->
    <figure class="plot fragment">
        <InsetPlot
            src={img("beh.png")}
            alt="Button-press correlation: around 0.31 for own team, near zero for other team, other group and time-shifted"
            width={1800}
            height={900}
            inset={img("beh_conditions.png")}
            insetAlt="Own team by condition: balanced and blinded about 0.32 (n.s.), HL high 0.37 above HL low 0.28 (p < .05)"
            insetSize={[1020, 900]}
            crop={behCrop}
            from={{ x: 250, y: 245, w: 185, h: 455 }}
            to={{ x: 860, y: 168, w: 580 }}
        />
        <p class="footnote">
            <sup>***</sup> p &lt; .001, <sup>*</sup> p &lt; .05, permutation
            tests; <sup>n.s.</sup> = not significant
        </p>
        <figcaption>
            dots: one team in one condition · black: mean ± SE over 9 groups ·
            inset: own team by condition
        </figcaption>
    </figure>
    {#snippet notes()}
        <p>
            So we get all these data, what can we do with it. Well, data
            collection and analysis is still on-going, but I am very happy to
            show you some preliminary results, and for this talk I'll mainly
            focus on coupling between participants.
        </p>
        <p>
            By coupling I mean: responses or actions that are aligned with, or
            similar to, those of the people on your team.
        </p>
        <p>
            Here you can see an example 6 second window into two players button
            presses during a trial. We can encode the left and right, apply some
            smoothing and correlate them together.
        </p>
        <p>
            [next] And we can see, behaviourally, we see a clear pattern
            emerging where participants button presses (perhaps unsurprisingly
            when they have shared control of a paddle) correlate much more with
            their teammates than with the other team, another group, or the
            circular shifted surrogate data.
        </p>
        <p>
            [next] Zooming in on the own-team column, by condition: main task
            and blinded are the same (n.s.). In the skill/rank condition, the
            high team's inputs were more coupled than the low team's (p &lt;
            .05).
        </p>
    {/snippet}
</Slide>

<Slide title="Psychological coupling" prompt="plot ratings" class="pair">
    <div class="pair-plots">
        <figure class="plot">
            <p class="plot-label">
                team identification <span>(SISI, 1–7)</span> · pre-condition + after
                each trial
            </p>
            <img
                src={img("sisi.png")}
                alt="Team identification ratings across a condition: blinded starts lowest and rises"
            />
            <figcaption>mean ± SE over groups</figcaption>
        </figure>
        <figure class="plot">
            <p class="plot-label">
                change from the <span>pre-condition</span> rating
            </p>
            <img
                src={img("sisi_change.png")}
                alt="Change in team identification from the pre-condition rating: blinded rises about 2 points, HL high about 1, balanced about 0.3, HL low stays near zero"
            />
            <figcaption>mean ± SE over groups</figcaption>
        </figure>
    </div>
    {#snippet notes()}
        <p>
            So behaviourally, participants align with their team-mates, but how
            do they feel about them?
        </p>
        <p>
            Using the Single-item social identification question: "I identify
            with my team", 1–7, participants answered this before each condition
            and after each trial that condition.
        </p>
        <ul>
            <li>
                Blinded (teammates hidden): identification before play is about
                2 points lower than in the main task, and catches up within the
                condition: the biggest change of all.
            </li>
            <li>
                Main task (balanced): already high before play, and stays there.
            </li>
            <li>
                Skill/rank: identification rises for the high team (about +1)
                and stays flat for the low team, but that's confounded with
                winning or losing each trial.
            </li>
        </ul>
        <p>
            [Stats, if asked: linear mixed models with random intercepts for
            group and participant. Rated vs actual performance is on an extra
            slide.]
        </p>
    {/snippet}
</Slide>

<Slide
    title="Neural coupling (preliminary)"
    prompt="plot isc"
    class="split result neural"
>
    <div class="explain">
        <p class="method">
            inter-subject correlation (ISC) of the maximally correlated
            component <Cite text={refs.parra2019} /> · fitted leaving one group out
            · chance: circularly shifted surrogates
        </p>
        <Comparisons compact />
    </div>
    <figure class="plot">
        <InsetPlot
            src={img("eeg.png")}
            alt="Trial-averaged ISC of the first component: highest for own team, lower for other team, near zero for other group and time-shifted; fronto-central topography"
            width={1800}
            height={900}
            inset={img("eeg_conditions.png")}
            insetAlt="Own-team ISC by condition: balanced and blinded about 0.020, HL high 0.024, HL low 0.020; no differences significant"
            insetSize={[1020, 900]}
            crop={eegCrop}
            from={{ x: 255, y: 250, w: 150, h: 490 }}
            to={{ x: 605, y: 168, w: 455 }}
        />
        <p class="footnote">
            <sup>***</sup> p &lt; .001 · <sup>**</sup> p &lt; .01 · <sup>*</sup>
            p &lt; .05 · <sup>n.s.</sup> not significant · permutation tests
        </p>
        <figcaption>
            dots: one team in one condition · black: mean ± SE over 9 groups ·
            inset: own team by condition · right: forward projection of C1
        </figcaption>
    </figure>
    {#snippet notes()}
        <p>
            And I guess the part everyone's been anxiously waiting for, the
            brain.
        </p>
        <p>
            Using inter-subject correlation, ISC, a method to find the component
            that is maximally correlated across participants.
        </p>
        <p>
            Chance level: surrogate data, made by circularly shifting to break
            time-dependency.
        </p>
        <p>
            And very nice to see that the participants brains and behaviour
            follow a similar pattern.
        </p>
        <p>
            The topography is the forward projection of the first ISC component:
            what it looks like on the scalp.
        </p>
        <p>
            [the inset] Own team by condition: no differences between the
            conditions yet, though high &gt; low trends the same way as
            behaviour.
        </p>
        <p>
            But there's a lot to disentangle here, of course. Participants on
            the same team share the game state and paddle and are likely
            attending to the same areas on the screen. This alone can explain
            most (if not all) of the correlation.
        </p>
        <p>
            [Preprocessing and the component, if asked: extra slides. 1–40 Hz,
            bad channels interpolated, average reference, EOG regressed out.]
        </p>
    {/snippet}
</Slide>
