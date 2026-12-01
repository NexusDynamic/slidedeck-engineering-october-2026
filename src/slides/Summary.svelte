<script lang="ts">
    import Slide from "../components/Slide.svelte";
    import Links from "../components/Links.svelte";
    import Cite from "../components/Cite.svelte";
    import { refs } from "../refs";
</script>

<Slide
    title="Summary and next steps"
    prompt="tail rise-together"
    class="summary"
>
    <div class="versus">
        <div class="card">
            <h3>So far</h3>
            <p>
                A naturalistic video-game task for measuring EEG in groups of
                six.
            </p>
            <dl class="levels-summary">
                <dt>behavioural</dt>
                <dd>more coordinated with own team</dd>
                <dt>psychological</dt>
                <dd>shaped by performance and by knowing your team</dd>
                <dt>neural</dt>
                <dd>highest within teams</dd>
            </dl>
        </div>
        <div class="card">
            <h3>Next</h3>
            <ul>
                <li>
                    How do the three kinds of coupling relate?
                    <small>analysis just started · still collecting</small>
                </li>
                <li>
                    Is ISC driven by shared action and gaze? <Cite
                        text={[refs.hamilton2021, refs.holroyd2022]}
                    />
                </li>
                <li>What are the oscillatory dynamics?</li>
                <li>What does the component reflect?</li>
            </ul>
        </div>
    </div>
    <Links />
    {#snippet notes()}
        <p>
            So that's all I have time for, but in summary, we have developed a
            naturalistic video-game task in which we can measure EEG from
            groups. We can see across behavioural, psychological and neural
            data, enhanced coupling within teams, when compared to other teams.
        </p>
        <p>Next:</p>
        <ul>
            <li>
                How the three kinds of coupling relate to each other: I've just
                started that analysis, and we're still collecting data.
            </li>
            <li>
                Whether ISC is entirely driven by shared attention action and
                stimulus.
            </li>
            <li>
                The oscillatory dynamics: rhythms are likely to show up in a
                task like this. I can mention that just looking at some of the
                data, it seems like an individual player (high or low
                performing) can have an significant influence on the whole
                team's performance, and we may also see leader/follower
                dynamics.
            </li>
            <li>
                And finally, we need to investigate what the ISC components we
                find represent cognitively.
            </li>
        </ul>
        <p>
            I'd be very happy for any ideas and input; all the data and code
            will be open source
        </p>
    {/snippet}
</Slide>
