# The representation is the interface

_What an AI can do when it watches you think instead of reading your prompt_

I have been reading about representation for a while and testing ideas with small prototypes: how people represent hard problems, what spatial arrangement does for thinking, and what a multimodal model could do with either. One idea kept pulling harder than the rest:

> **Representation might be part of the thinking itself.**

When someone puts an idea on paper, in a diagram or on a canvas, they record a thought. They also get it out of their head, move it closer to something, pull it apart, group it, connect it. Often what changes the thought is where it sits and what it sits beside.

That led to a question, and to a small prototype built to test it: **what happens if an AI can observe that representation directly?**

The setup is small. You arrange post-its on a canvas, a machine-readable description of the board updates as you work, and an AI companion watches it change. Now and then it says something about what you did, or proposes an edit you can accept or ignore.

Here is one moment from it. Three notes about a product's first week had drifted close together: onboarding takes three days, churn is highest in week one, support tickets peak on day two. A fourth, _pricing is not the objection_, sat alone on the far side of the canvas. I drew an arrow from the onboarding note across to it and paused. A few seconds later the companion said:

> "Onboarding time now points explicitly to pricing not being the objection — the friction story is sharpening into a cause."

![The companion's top-centre chip carrying its latest remark, with the transcript open beneath it showing both remarks, one about three notes clustering and one about the arrow drawn to a note far across the canvas](images/companion-remark.png)

_The arrow, and at the top what the companion said about it. Its earlier remark, about the three notes on the left, sits beneath._

I hadn't asked it anything. The rest of this essay is about what the AI has to be given for a remark like that to be possible, and about what it still can't see.

---

## Starting small

I kept the building blocks few on purpose. The goal was never to model every way of thinking, only to build something narrow enough to test the hypothesis on.

An idea is a note with some text, and today that is the only kind of thing on the board. Every node is a `post_it`. Between notes there are two kinds of structure, the arrows a person draws and whatever the arrangement implies through distance. Each note can have a reach that decides how far its influence extends. And every move, every arrow and every change of reach can be observed as it happens.

All of it is written into a single JSON description of the board, which the rest of this essay calls the document.

![The canvas with contextual-field overlays, influence badges, and the live canonical-JSON inspector](images/inspector-hero.png)

_The board on the left, and on the right the inspector, showing the document the AI reads as it updates._

---

## Three kinds of evidence, kept apart

These signals are different kinds of information, and the design's first commitment is that they never get collapsed into one.

```mermaid
graph TD
    canvas(["CANVAS"])
    content["<b>Content</b>"]
    spatial["<b>Spatial</b>"]
    relation["<b>Relation</b>"]
    canvas --> content
    canvas --> spatial
    canvas --> relation
    content --> text["text"]
    spatial --> distance["distance"]
    distance --> influence["influence"]
    relation --> arrow["arrow"]
    arrow --> gravity["gravity"]

    classDef semantic fill:#eef7ee,stroke:#5a5,color:#243;
    classDef implicit fill:#fff7e6,stroke:#c93,color:#663;
    classDef explicit fill:#eef2fb,stroke:#55a,color:#224;
    class content,text semantic;
    class spatial,distance,influence implicit;
    class relation,arrow,gravity explicit;
```

Content is semantic evidence, what a note says. Spatial influence is an implicit signal, how the notes are organised in space. Relational gravity is an explicit signal, a relationship the person stated by drawing it.

This would be a schema decision if the three always agreed. They don't. Two ideas can sit side by side with no relationship in the person's head, and two ideas at opposite ends of the canvas can be the most connected pair on the board. Collapsing both into one notion of "related" destroys the only signal worth having.

So the document keeps them apart. What the layout implies lives in `spatialContext.influences`. What the person stated lives in `relations`, where every arrow carries its strength as a `gravity` between 0 and 1.

The rule is that the two are never _conflated_, which is weaker than never combined, and I mean the difference. A reader that needs one ranking number can have it. The inspector shows an effective strength for every connected pair, a blend that gives the arrow three quarters of the weight and proximity the rest. But that number sits beside its two inputs instead of replacing them, and it carries the name of its formula, `intent_weighted`, so the unmixed signals are always still there. The three-quarters weight is a guess. Nothing measures it against a real task yet.

---

## Context is a field, not a point

I don't think the meaning of something on a canvas comes only from the thing itself. The space around an idea, the ideas near it and what the person is doing in that area are part of what it means. So the model looks at the field that forms around an idea rather than at the idea alone.

Concretely, a note can declare a radius, and proximity becomes a continuous signal instead of a yes or no. A neighbour inside the reach receives influence that fades with distance. A neighbour outside it receives nothing.

![Three post-its with two contextual fields drawn as overlapping dashed reach circles](images/contextual-field-overlay.png)

_Two notes with a reach, drawn as dashed circles. The third note has none._

This is not an edge. Proximity is an implicit signal of organisation. It does not mean:

> "These two concepts are semantically related."

It means:

> "The person has positioned these things within a particular spatial context."

The rest of the design keeps coming back to that distinction.

Influence is also directional, which is easiest to see on the canvas. Selecting a note badges every note it is spatially related to, in both directions at once. With User research selected, the badge over Design spike reads:

```text
→ 0.116     how much the selected note reaches this one
← 0.000     how much this one reaches the selected note
442 u       centre-to-centre distance, symmetric, so stated once
```

![The selected post-it, with each in-range note badged by its outgoing and incoming influence and the distance between them](images/influence-badges.png)

_User research selected. Each badge gives the influence out, the influence back, and the distance._

User research has a wide reach, so it touches Design spike from 442 units away. Design spike's reach is shorter. It gets as far as Launch Friday, 366 units away, and stops short of User research, so its influence back is zero. One distance, two answers, and no semantic relation anywhere in it.

---

## An arrow is a different claim

An arrow says something proximity can't. It says there is a specific relationship between two notes, and that a person put it there. The system records it separately from proximity.

![Four post-its spread across the canvas, with two arrows connecting them, one labelled 'constrains'](images/gravity-canvas.png)

_Four notes and two arrows. Only one arrow says what kind of relationship it is._

Call it **relational gravity**, a force the person authors. Here is what the board above says, in the document:

```json
"relations": {
	"r1": { "id": "r1", "from": "n4", "to": "n1", "gravity": 1, "type": "constrains" },
	"r2": { "id": "r2", "from": "n3", "to": "n2", "gravity": 1 }
}
```

The second relation has no `type`, and that absence is on purpose. An unlabelled arrow means "connected, and I didn't say why". That is a different claim from `related_to`, and inventing the word would be the very inference this representation refuses to make.

`gravity` is how strongly the person says the relation holds. Both arrows here are at `1`, because drawing an arrow on purpose is the strongest assertion the tool offers. It can be turned down to say "related, but loosely", and nothing about the layout moves it. Influence is a function of where the notes sit. Gravity isn't.

So an arrow stays at full strength when its notes are dragged apart, while influence changes with every move. The two layers answer to different events:

```mermaid
flowchart TB
    subgraph si["Spatial influence (continuous)"]
        direction LR
        move["the person moves a note"] --> scores["every influence score changes"]
    end
    subgraph rg["Relational gravity (discrete)"]
        direction LR
        draw["the person draws or removes an arrow"] --> set["the relation set changes"]
        move2["the person moves a note"] -.->|"no effect"| set
    end
    si ~~~ rg

    classDef implicit fill:#fff7e6,stroke:#c93,color:#663;
    classDef explicit fill:#eef2fb,stroke:#55a,color:#224;
    class move,scores implicit;
    class draw,set,move2 explicit;
```

---

## Grounding

So far this has been about what the document says. The simplest test of it needs no live canvas. Export one image of the board, hand it to a multimodal model together with the document, and see what the model does with the pair.

For that to work, the document has to be tied explicitly to the picture.

Every note and every arrow has a stable identity that maps to a specific visual object. That removes an ambiguity. The model doesn't have to work out which region of an image belongs to which object, because the representation states the mapping, and it can reason about:

> N3 → this exact visual object → this exact position → this exact content → these exact relationships.

In practice that means an exported image in which every note is outlined and labelled and every arrow carries a badge, plus a block of JSON that says which label is which:

![The exported PNG: each post-it outlined in pink and labelled N1, N2, N3, and the relation arrow badged R1 g 0.60](images/grounded-screenshot.png)

_The exported image. Every label on it is a key into the JSON below._

```json
"grounding": {
	"image": { "width": 1520, "height": 1160 },
	"nodes": {
		"N1": { "nodeId": "research", "bbox": [80, 80, 560, 400] },
		"N2": { "nodeId": "design", "bbox": [960, 160, 1440, 480] },
		"N3": { "nodeId": "launch", "bbox": [540, 760, 1020, 1080] }
	},
	"relations": {
		"R1": { "relationId": "r1", "bbox": [428, 400, 659, 741], "badge": [543, 570] }
	}
}
```

The arrow's badge reads `R1 g 0.60`. The `g` says the number is a gravity, and the `R1` is the key into `relations`, so the mark in the picture joins to the record in the JSON the way `N1` does for a note.

---

## What a model did with it

I tested the representation by giving Gemini the grounded image and the JSON together, then asking it to ground each entity to its visual object, reason about position and proximity, compare conceptual relationships with the spatial layout, and separate relations that were drawn from ones merely inferable from content or distance.

I ran it by hand and kept no transcripts, so read it as the reason the design felt worth continuing, not as a result. The image below reconstructs the board I was testing and was exported at the time, before arrows were grounded, which is why its two arrows have no badges.

![The same four notes exported as a grounded screenshot, each outlined in pink and labelled N1 to N4, with both relation arrows visible but unbadged](images/gravity-canvas-grounded.png)

_The board from the arrows section, as the model was given it._

The model identified the structure the arrows assert, and separately derived a different one from what the notes say:

```mermaid
flowchart TB
    subgraph drawn["What the person drew (explicit)"]
        direction LR
        e4["N4"] --> e1["N1"]
        e3["N3"] --> e2["N2"]
    end
    subgraph read["What the content implies (inferred)"]
        direction LR
        s4["N4"] --> s3["N3"] --> s1["N1"] --> s2["N2"]
    end
    drawn ~~~ read

    classDef explicit fill:#eef2fb,stroke:#55a,color:#224;
    classDef semantic fill:#eef7ee,stroke:#5a5,color:#243;
    class e1,e2,e3,e4 explicit;
    class s1,s2,s3,s4 semantic;
```

Read as text, its chain runs from _Human thinking happens in space_ to _A canvas is a spatial representation_ to _AI can only reason over what is represented_ to _So the canvas becomes the shared substrate_, an argument in four steps. The arrows only tie the first step to the third and the second to the fourth.

I don't much care whether it found the "correct" graph. What I care about is that the representation let it **see the disagreement between two layers of evidence** without averaging them into one.

---

## Change, not state

This is the part I find most interesting, and where the design stops being a schema.

Representation isn't a thing you arrive at. It changes while you think:

I move an idea.  
I bring another idea next to it.  
I make a connection.  
I select one and work on it.  
Then I change my mind.

For an AI, the most useful information might not be the final board at all. It might be the **process of change**, so the representation has to make change observable, as well as state.

It does that without keeping a second copy of anything. The prototype compares two snapshots of the document and restates the difference as an ordered stream of events: a note moved, a field entered or left, an arrow drawn, a gravity turned down. A drag produces an event on every frame, so it groups the events into an **episode**, everything between one pause and the next, folded into a single before and after that reads like one gesture.

![The inspector after the drag: B dragged out of range with influence 0, the A→B relation intact at gravity 1.00, and field_exited, node_moved and relation_created in the event log](images/event-stream.png)

_The inspector after B was dragged out of A's reach. The arrow still runs off to the right, towards B._

That panel is the whole argument in one screenshot. Note B has been dragged far out of A's reach and its influence has fallen to `0.000`, while the arrow from A to B still stands at `1.00`. Proximity and intent moved independently, and the stream reported them independently, as a `field_exited` and never a `relation_deleted`, because moving a note cannot revoke a claim the person made. The pair's effective strength is `0.750`, held up by the arrow alone.

The fourth line of that list is the one the prototype can't see. Selecting a note and working on it is attention, and attention leaves no trace, so of those five moves it sees four.

Editing a note's text emits no event either, and that is a decision. The event vocabulary is spatial. A text event would be the first that isn't, and the meaning of the words is the part of the picture the system still won't make claims about. The AI reads the new text the next time it is asked; a rewrite just never prompts it.

---

## Deciding when to speak

The companion isn't there to comment on everything. The part of it that watches, which I call the observer, reads the changes in context and decides whether any of it is worth saying. Usually it isn't.

```mermaid
flowchart TB
    events[["event stream"]] --> episode["episode<br/><i>after a pause</i>"]
    episode --> gate{"meaningful?"}
    gate --> slot["a slot in the queue"]
    slot --> model{{"observer reads the change"}}
    reading[("standing reading<br/>of the board")] -.-> model
    model --> door{"still true?"}
    door --> voice["a spoken remark"]
    gate -.->|"no"| quiet["silence"]
    model -.->|"nothing to say"| quiet
    door -.->|"too old, or<br/>the board moved on"| quiet

    classDef built fill:#eef7ee,stroke:#5a5,color:#243;
    classDef hush fill:#f4f4f5,stroke:#999,color:#444;
    classDef held fill:#eef2fb,stroke:#55a,color:#224;
    class events,episode,gate,slot,model,door,voice built;
    class quiet hush;
    class reading held;
```

There are three gates, and each answers a different question.

The first is local, cheap and dumb on purpose. An episode with no structural change, only influence nudges too small to matter, is dropped before it reaches the network. Whatever survives is worth _asking_ about.

The second is the model's. It decides whether the change is worth _speaking_ about, and **silence is a first-class answer**, returned as structured output rather than detected in prose. It is the most common outcome.

The third exists because thinking takes time and people keep working. Every gesture gets a slot in a queue, the thinking runs in parallel, and the remarks are spoken in the order the gestures happened. By the time a remark's turn comes the board may have moved on, so it is checked at the door. A remark older than thirty seconds is dropped, and so is one about a note since deleted or a drag since undone. That gives silence a second form. The model had something to say, and it stopped being true before it could be said.

What the observer receives is not a list of ids. The notes in the episode arrive as their own text, with every arrow touching them, including arrows drawn ten episodes ago, because "you pulled them apart but kept the connection" only makes sense if the arrow is in the picture. The last few remarks come along too, so it varies its phrasing instead of narrating the same trend at every pause.

It also gets a standing reading of the board. A separate pass reads the whole board and writes down what it takes the board to be about: the themes and which notes belong to each, a one-line reading, the story the notes tell, and the tensions between them. Every later request carries that reading, along with how far the board has drifted since it was taken. Drift counts what changes meaning, so tidying the layout never pays for a re-read, and once enough has changed the board is read again. The observer ends up judging each gesture against a picture of the whole board rather than the gesture alone.

Then I added voice. I make a few changes, pause, and the companion may say something about a connection, about two ideas drawing together, or about the note I'm working on. The words appear as the voice says them, so the sentence arrives at the pace it is spoken.

The wait before it speaks is real and measured. Roughly six seconds pass between "stopped dragging" and the voice, and a small hint covers most of them and says what the companion is doing, so there's no spinner.

The remark at the top of this essay came out of this. It is about an arrow drawn to a note on the far side of the canvas, the case the separation of signals exists for: proximity says those two notes are unrelated, and the person has just said otherwise. The model read the arrow as the onboarding note pointing at pricing not being the objection, and the friction story sharpening into a cause. The remark before it came from three notes drifting into one another's fields, and named early friction as their possible common thread.

It feels nothing like a chatbot. I build a representation, and the model watches it change.

---

## Attention runs one way

Back to the move the prototype can't see. Half of attention is built, in the opposite direction from the one I set out to build.

The person can see the companion's attention. While it speaks, the notes its remark is about are lit, a soft region around them and a ring on each, gone when the remark ends. By default the camera follows and frames those notes, so a remark about something off-screen brings it into view. You always know what the AI is looking at.

The reverse isn't true. Selecting a note lights up its field and brings up the influence badges, but the selection never enters the document, fires no event and never reaches the observer. The AI can see that you moved something and can't see what you're looking at. A shared space where only one side's gaze shows is half of what this essay argues for, and it is the half I would build next.

---

## A shared space

**The representation becomes a shared space between the human and the AI.** The human manipulates it. The AI observes and interprets it. What the AI says changes the human's thinking, which changes the representation again. The interaction stops being a one-way `input → output` relationship and becomes a loop.

```mermaid
flowchart TB
    thinking["Human thinking"] --> interaction["Spatial interaction"]
    interaction --> canvas["Canvas"]
    canvas --> rep["Machine-readable<br/>representation"]
    rep --> change["Change, as it happens<br/>events → episodes"]
    change --> reasoning["The observer's<br/>interpretation"]
    reasoning --> spoken["A spoken remark"]
    spoken --> thinking
    reasoning --> extend["The AI proposes edits<br/><i>(ghosts until accepted)</i>"]
    extend --> thinking

    classDef built fill:#eef7ee,stroke:#5a5,color:#243;
    class thinking,interaction,canvas,rep,change,reasoning,spoken,extend built;
```

All of that loop runs today, including the branch where the AI writes. Observation still only speaks; watching stops at a sentence, by design. Two other actions go further. One proposes which notes belong together. The other reads the whole board through a lens you pick, a critic, an analyst, a gap finder or a synthesizer, and proposes new notes and arrows. Every proposal appears as a ghost, and nothing lands until the person accepts it, one item at a time or all at once.

![A reflection pending on the canvas: proposed notes as dashed ghost cards, and a panel listing each proposed note and arrow with accept and dismiss controls](images/agent-write-back.png)

_A reflection waiting on the board. Its reading sits at the top, the proposed notes stand to the right as ghosts, and the panel lists each proposal with its own accept and dismiss._

Only grouping arrives unasked, and only after a gesture the observer chose to stay quiet about, on a board with a few scattered ideas, at most once a minute. Reflection runs only when someone asks.

The person holds the pen on every edit. The loop still closes through them; it just no longer needs them to have thought of the edit first.

Accepting has a cost the design hasn't paid yet. The separation between what the layout implies and what the person stated is clean as long as every arrow came from the person, and that is no longer quite true. An arrow the companion suggested and the person accepted also lands in `relations`, at full gravity, because accepting it is the same explicit claim as drawing it. The canvas still tells the two apart, since an accepted agent arrow is drawn grey and dashed. The document doesn't. The record that should hold "what the person said" now also holds "what the person agreed to when the AI said it", and nothing marks which is which. For a design built on keeping the provenance of evidence apart, I think that is the sharpest open problem it has.

Before any of this existed, I listed what an observer in that position might notice:

- two semantically related ideas that have become spatially separated,
- a cluster forming around a concept,
- an explicit relation that conflicts with the surrounding spatial structure,
- an unexplored gap between two conceptual clusters,
- a new pattern emerging from how the person is manipulating the canvas.

One is now a lens by name: the gap finder reflects on the fourth. The others describe an observer that notices and proposes on its own, mid-gesture, with nothing pressed, and that is still ahead.

---

## What isn't built

The representation has three gaps. There are no image nodes; the node model was built to hold an image or a link beside text, and nothing has been added. The person's attention never enters the document or the episode, only what the canvas draws. And a change in meaning has no event, because a text event would be the first non-spatial one and hasn't been added lightly.

The AI's side of the loop is missing three more things. It has no initiative to write. It never decides on its own that an edit beats a remark. It has no vocabulary for relations, so `explains`, `supports` and `contradicts` mean whatever someone typed, not types the system knows. And it leaves no signature, since an arrow it proposed and the person accepted looks, in `relations`, exactly like one the person drew.

---

## Where this points

**The canvas is not the interface to the AI. The representation is.** The canvas is where the human thinks. The representation is the common ground where the human and the AI watch the same thinking in different ways.

Underneath that is a broader claim about structure. A canvas can be something to compute over, as well as something to draw on. Most digital environments organise information through explicit hierarchy. Here, structure comes from configuration instead. Something doesn't need to be _inside_ a folder to belong to the same context. It may only need to end up near the things it belongs with.

Put as a hypothesis:

> If we turn an interactive environment into an explicit, machine-readable representation, an AI can reason about the environment itself, along with the content rendered inside it.

This sits in the Tools for Thought tradition. The human keeps doing the thinking. The AI gets access to the same external space they're already thinking in, and takes part there.

Which is why I no longer think the interesting framing is:

> _"What happens when AI is given a representation of thinking rather than a prompt?"_

The question goes one step further:

> _"What happens when AI shares the representation through which our thoughts are evolving?"_

I don't know where that goes yet. It is a more interesting thing to explore than `input → model → output`. Nothing about the prototype answers it. It works well enough to let me think about it.

---

_The [README](../README.md) is the short version of this argument. [`CODEMAP.md`](../CODEMAP.md) documents the system that was actually built, and where each piece of it lives._
