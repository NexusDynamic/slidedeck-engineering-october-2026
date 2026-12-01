<script lang="ts">
    import Callout from "$site/components/Callout.svelte";
    import game from "$siteStatic/_assets/images/_vault/rise-together/rise-together.webp";
    import Slide from "../components/Slide.svelte";
    import Cite from "../components/Cite.svelte";
    import { refs } from "../refs";

    // the group stage: the main task in the middle, a control on each side (the ids are the
    // colours of the plots' conditions)
    const conditions = [
        {
            id: "matched",
            name: "Main task",
            role: "",
            sub: "rank-balanced teams, teammates known",
            tests: "",
        },
        {
            id: "control",
            name: "Blinded",
            role: "control",
            sub: "rank-balanced, but teammates <b>hidden</b>",
            tests: "knowing your team",
        },
        {
            id: "mismatched",
            name: "Skill / rank",
            role: "control",
            sub: "rank-sorted: one high team, one low team",
            tests: "skill difference",
        },
    ];
</script>

<Slide
    title="Rise Together: a game for social research"
    prompt="cat paradigm.md"
    class="split game"
>
    <div>
        <ul class="lead">
            <li>
                Each team of three lifts <strong>one</strong> paddle; full speed needs
                every player.
            </li>
            <li>Both teams play at once. The team that gets further wins.</li>
            <li class="built">
                Tablets, phones and browsers; every event timed with Lab
                Streaming Layer via liblsl.dart <Cite text={refs.ring2026} />.
            </li>
        </ul>
        <Callout label="RESEARCH QUESTION">
            <p>
                Do people on the same team show enhanced <em>neural</em> and
                <em>behavioural</em> coordination?
            </p>
        </Callout>
    </div>
    <figure>
        <img
            src={game}
            alt="The Rise Together game: a ball balanced on a paddle, with lift-left and lift-right buttons"
        />
        <figcaption>one team's view</figcaption>
    </figure>
    {#snippet notes()}
        <p>
            So, with the intention of building an experiment that more closely
            resembles real-world interactions, I've designed a video game
            intended to be used for social research: Rise Together.
        </p>
        <p>
            Each player has only two buttons that they press with their thumbs.
            Lift Left, Lift Right, which raises the corresponding side of this
            paddle. Each player (on a 3 person team) contributes 1/3 of the
            paddle's lift, so the team only does well if everyone works
            together.
        </p>
        <p>
            Both teams can see each other's progress, so they are competing to
            get further. Interaction is real time and unscripted, and we record
            the physics states and button preses throughout the experiment.
        </p>
        <p>
            It's one Flutter/Dart codebase for tablets, phones, desktop and
            browser, making it easily portable outside the lab. and I wrote the
            liblsl dart library, which provides Lab streaming layer
            functionality and the library and validation are published in the
            Journal of Open Source Software.
        </p>
        <p>
            With this setup we can ask the question: Do people on the same team
            show enhanced neural and behavioural coordination?
        </p>
    {/snippet}
</Slide>

<Slide title="Experiment design" prompt="cat design.md" class="design">
    <p class="design-n">
        <span class="stat">N = 51</span> · 9 groups of 6 (3 excluded) · EEG · EMG
        · IMU
    </p>
    <div class="design-tree">
        <div class="phase" style:grid-column="1">
            <b>Motor baseline</b><small>3 min</small>
        </div>
        <div class="phase" style:grid-column="2">
            <b>Individual</b><small>3 × 5 min → skill rank</small>
        </div>
        <div class="phase joint" style:grid-column="3 / 5">
            <b>Group</b><small>
                3 tasks × 5 trials · teams of 3 vs 3, new teams each task
            </small>
        </div>
        <svg
            class="branches"
            viewBox="0 0 1000 60"
            preserveAspectRatio="none"
            aria-hidden="true"
        >
            <path
                d="M671 0 V30 M157 60 V30 H843 V60 M500 30 V60"
                vector-effect="non-scaling-stroke"
            />
        </svg>
        <p class="counterbalance">task order counterbalanced across groups</p>
        {#each conditions as c (c.id)}
            <div class="cond-card {c.id}" class:main={!c.role}>
                {#if c.role}<span class="role">{c.role}</span>{/if}
                <b>{c.name}</b>
                <small>{@html c.sub}</small>
                {#if c.tests}<small class="tests">
                        controls for: {c.tests}
                    </small>{/if}
            </div>
        {/each}
        <p class="skill-match"><span>between-team skill match</span></p>
    </div>
    {#snippet notes()}
        <p>
            Each person first plays alone; Which besides serving as a practice
            for participants, allows us to get a ranking of players by skill,
            which are used to create the conditions where they play in teams.
        </p>
        <ul>
            <li>
                In the main task teams are rank-balanced, and players know who
                is on their team.
            </li>
            <li>
                In the Blinded control we also have rank-balanced teams, but
                players don't know who their teammates are.
            </li>
            <li>
                Skill control we put the top 3 vs bottom 3 peforming players on
                teams; and we saw that the high-performing team won nearly every
                trial (~95%).
            </li>
        </ul>
        <p>
            Just a nod to the minimal group paradigm from the 1970s, we can
            arbitrarily assing people in to groups, and they will start showing
            group behaviours like in- and out-group biases.
        </p>
        <p>
            From the participants, we get EEG, EMG and IMU data, as well as
            survey responses and all of the in-game interactions.
        </p>
    {/snippet}
</Slide>
