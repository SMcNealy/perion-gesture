# perion-gesture

**Perion Gesture: the quiet language of the wrist.**

> Every major shift in computing has been a shift in where the computer lives, and in how much of your attention it demands.
>
> Mainframes lived in rooms. Desktops lived on desks. Laptops lived in bags. Phones live in pockets and hands. The next computer will live on the body: worn, spoken to, glanced at, and then out of the way.
>
> Voice starts most actions on that computer. Gesture finishes them. A tap to confirm. A swipe to dismiss. A squeeze to hold a moment. **Perion Gesture is that finishing language, specified in full.**

This is a concept and early prototype project by Sherod McNealy, founder of McNealy Technologies in Charlotte, NC, built in public. There is no finished hardware here, and nothing in this repository should be read as a finished product. What is here is the complete gesture vocabulary for Perion Loop, the rules that keep gestures from colliding with each other, the accessibility commitments that keep the language usable by more bodies, and the exact map from each gesture to a Perion OS action.

## Why gesture needs its own project

Voice is powerful and public. You cannot always speak, and you should not have to. In a meeting, on a train, in a quiet room, or in a loud one, the wrist can answer without a word.

Gesture is also the safety layer of the whole system. Perion Voice proposes. Perion Loop confirms. That confirmation is a gesture. If the gesture language is vague, the safety model is vague. So this project treats gesture with the same seriousness as an operating system treats its permissions model: small, explicit, and hard to trigger by accident.

Three principles govern everything below:

1. **Few gestures, done reliably.** A small vocabulary people can learn in a day and trust for years beats a large vocabulary that misfires.
2. **Consequential actions need a deliberate gesture.** Sending, paying, sharing, and deleting never happen on the easiest motion.
3. **Every gesture has an undo or a dismiss.** The system should be easy to correct in the same language it was commanded in.

## Where Gesture sits in the system

| Part | What it is | How Gesture works with it |
| --- | --- | --- |
| Perion OS | The operating system after the smartphone | Gesture events become OS intents, routed the same way voice intents are |
| Perion Sight | The glasses: glanceable display, perception, voice input | Sight shows what a gesture just did, in one line, then clears |
| Perion Loop | The wrist band: quiet input, confirmation, gestures, haptics | Loop is where gestures happen, and where haptics answer them |
| Perion Mind | The intelligence layer: memory, context, reasoning | Mind supplies context, but never upgrades a casual gesture into a consequential one |
| Perion Recall | The signature spatial memory app | A squeeze marks a moment, only while capture is explicitly on |
| Perion Voice | The voice-command prototype | Voice proposes, Gesture confirms or dismisses, at exactly the point the two projects meet |

## The core vocabulary

The core vocabulary is eight gestures. Everything else in this document is either a variation, a rule, or a future extension. If a proposed new gesture cannot explain why the core eight are not enough, it does not enter the core.

| Gesture | How it is done | Primary meaning | Perion OS action |
| --- | --- | --- | --- |
| Single tap | One short tap on the band or its surface | Confirm, select, acknowledge | loop.confirm |
| Double tap | Two short taps in quick succession | Mark, quick action | loop.mark or context quick action |
| Long press | Press and hold for about one second | Open the current context menu on Sight | loop.context |
| Swipe forward | Short swipe toward the hand | Next, advance, scroll forward | loop.next |
| Swipe back | Short swipe toward the elbow | Back, previous, scroll back | loop.back |
| Squeeze | Close the hand around the band briefly | Hold this moment for Recall | recall.mark |
| Wrist turn out | Rotate the wrist outward, palm turning away | Dismiss, clear the glance | sight.dismiss |
| Wrist turn in | Rotate the wrist inward, palm turning toward the body | Summon, show the current glance | sight.show |

### Tap family

**Single tap** is the yes of the system. It confirms a pending voice proposal, selects the highlighted item on Sight, and acknowledges a haptic prompt. It is deliberately the easiest gesture, so it is never assigned to anything irreversible on its own.

**Double tap** is the quick action. In Recall it marks a moment when capture is on. On a glance it runs the glance's one suggested action, such as opening directions from an arrival time. Double tap is faster than a menu and slower than an accident.

**Long press** opens context. Sight shows the short list of things that can be done with whatever is current: the glance, the moment, the reminder, the message. Swipe moves through the list, single tap chooses, wrist turn out closes it without choosing.

### Swipe family

**Swipe forward** and **swipe back** move through things in order: glances, list items, moments on a timeline, photos held in Recall. Direction is physical and consistent everywhere in the system. Forward always means toward what is next. Back always means toward what came before. No app may reverse the meaning.

### Squeeze

**Squeeze** is the Recall gesture. While capture is explicitly on, a squeeze holds the current moment with emphasis: this one matters. While capture is off, a squeeze does nothing to memory. It may offer, on Sight, a one line prompt asking whether to start capture, and that prompt itself needs a single tap to accept. Gesture never turns capture on by accident or by implication.

Squeeze is also the deliberate gesture for consequential confirmations when voice started the action. A reply proposed by voice can be sent with a single tap only when it is low stakes and reversible. A payment, a share to a new person, or a deletion requires a squeeze, held slightly longer, so the body has time to change its mind.

### Wrist turns

**Wrist turn out** dismisses. It clears the current Sight glance, closes a context list, and cancels a pending proposal. It is the no and the never mind of the system, and it always works, in every context, with no exceptions.

**Wrist turn in** summons. It asks Sight to show the current glance again: the next meeting, the held reminder, the last marked moment. If there is nothing current, Sight stays dark and Loop gives a short double pulse that means nothing to show. The system does not invent content to fill a summon.

## Haptics: how the system answers

Gesture is a two way language. Loop answers each recognized gesture with a distinct haptic, so the wearer can act without looking.

| Haptic | Feel | Meaning |
| --- | --- | --- |
| Single short pulse | One tap on the wrist | Gesture recognized, action done |
| Double short pulse | Two quick taps | Nothing to show, or nothing pending |
| Long pulse | One sustained press of feeling | Capture state changed, or a moment held with emphasis |
| Rising pair | Two pulses, second stronger | A proposal is waiting for confirmation |
| Falling pair | Two pulses, second weaker | Proposal dismissed or expired |
| Triple pulse | Three even taps | Attention needed soon, not now |

Haptics are confirmation, not decoration. The same action always produces the same haptic, on every surface of the system, so the language can be learned by feel alone.

## Conflict rules

Gestures collide in real life. You wave, you grip a rail, you carry a bag, you applaud. The conflict rules exist so ordinary movement is never read as command.

1. **One gesture at a time.** While a gesture is being recognized, no second gesture starts. The first clear gesture wins, the rest of the motion is ignored until the wrist returns to rest.
2. **Rest is the separator.** Two gestures in a row require a brief return to a neutral wrist position between them, except for double tap, which has its own tight timing window.
3. **Tap beats swipe on ambiguity.** If a motion could be read as either, the system chooses the less consequential reading. A tap can be corrected. A swipe that sent something cannot.
4. **Consequential needs context.** Squeeze to confirm a payment or a share only works while that proposal is actually pending and shown on Sight. The same squeeze at any other time is just the Recall gesture or nothing.
5. **Dismiss always wins.** A wrist turn out during any pending state cancels that state first, before any other interpretation. There is no context where dismiss is reinterpreted as confirm.
6. **Motion locks command.** During running, cycling, driving detection, or rapid repeated wrist motion, the vocabulary narrows to tap and dismiss only. Full gesture returns when the wrist is calm.
7. **No gesture from absence.** Removing Loop ends gesture input entirely. Presence is identity in the Perion model: band on wrist means the wearer is present, band off means input is locked, not merely idle.
8. **Voice and gesture do not race.** If a voice proposal and a gesture arrive together, the gesture decides the proposal: tap confirms, turn out dismisses, anything else leaves the proposal pending until it expires.

## Accessibility commitments

A gesture language that only works for one kind of body is a failed language. These commitments are part of the spec, not a later add on.

- **Every gesture has a voice equivalent, and every voice action has a gesture path where safety allows.** No capability is locked behind one input mode.
- **Timing windows are adjustable.** Double tap speed, long press duration, and squeeze hold time can all be widened in settings, per wearer.
- **Force thresholds are adjustable.** Tap and squeeze recognition adapts to grip strength, and can be recalibrated at any time.
- **Either wrist, either orientation.** The vocabulary mirrors correctly on the left or right wrist, and swipe direction follows the wearer's own forward, not a fixed hardware direction.
- **Reduced motion mode.** Wrist turns can be replaced with tap patterns for wearers who cannot rotate the wrist comfortably: triple tap to dismiss, tap and hold variation to summon.
- **No gesture only information.** Anything communicated by haptics is also available on Sight or by voice on request. Feel is a shortcut, never the only channel.
- **Learning mode.** New wearers can practice each gesture with Sight showing what was recognized, until the language is reliable, before it controls anything consequential.

## How gestures map to OS actions

Gesture events enter Perion OS as intents, in the same shape Perion Voice produces from speech. That symmetry is deliberate: one action pipeline, two front doors.

```text
Physical gesture on Loop
        |
        v
Recognize: match motion to the core vocabulary, apply conflict rules
        |
        v
Context check: what is pending, what is showing, is capture on
        |
        v
Intent: loop.confirm, sight.dismiss, recall.mark, and so on
        |
        v
Action in Perion OS, with Sight glance and Loop haptic as the receipt
```

Worked examples:

- Voice says a reply is ready and shows it on Sight. **Single tap** sends it. **Wrist turn out** discards it. Nothing sends on its own.
- Capture is on during a conversation that matters. **Squeeze** holds the moment for Recall. Loop answers with a long pulse. Sight shows one line: Moment held.
- A reminder glance appears at the wrong moment. **Wrist turn out** clears it. The reminder is deferred, not deleted, and Mind will surface it again at a better time.
- A payment proposal appears. **Single tap** does nothing except show the amount again. **Squeeze and hold** confirms. The two step shape is the point.

## Privacy and safety posture

- Gesture input is processed on device. Motion patterns do not leave Loop for recognition.
- Gesture history is not a product. The system keeps what an action did, not a raw recording of how the wrist moved all day.
- Capture remains explicit. No gesture, sequence, or context can start Recall capture silently. The capture indicator on Sight and the long pulse on Loop both fire when capture state changes.
- Dismiss and lock are always available. Turning the band off, removing it, or a wrist turn out in a pending state all move the system toward less exposure, never more.

## The forward view: 10, 15, and 20 years

This is a forecast, not a promise: a reasoned view of where gesture as an interface is heading.

### 10 years: phone-assisted wearables

Bands and glasses borrow compute from the phone, and gesture recognition gets reliable for a small core vocabulary. The design work of this decade is restraint: proving that eight gestures, done well, cover most of daily computing, and resisting the urge to add a ninth for every new feature.

### 15 years: the wearable becomes primary

The wearable becomes the main computer, and gesture becomes the default confirmation and navigation layer for it. Children learn tap, swipe, squeeze the way earlier generations learned the mouse. Accessibility tuning becomes personal and automatic, fitted to each wearer's motion the way lenses are fitted to eyes.

### 20 years: ambient intelligence

Intelligence is woven into glasses, wrist, ear, and room. Gesture is no longer a feature of one band. It is a shared physical language across devices and spaces: dismiss in the kitchen works like dismiss at the desk. The vocabulary stays small, because a language everyone shares cannot keep changing.

## System and concept pricing

All prices below are **concept-stage target pricing** only. They are design targets for positioning the system as premium but reachable, not offers, and not a claim about a finished product.

| Product | Concept-stage target pricing | What it covers |
| --- | --- | --- |
| Perion Mind | $19/mo or $190/yr | The intelligence layer: deeper recall, richer context, cloud reasoning |
| Perion Sight | $749 | The glasses: glanceable display, perception, voice input |
| Perion Loop | $249 | The wrist band: quiet input, confirmation, gestures, haptics |
| Bundle | $899 | Sight and Loop together as one system |

Perion Gesture is part of Perion OS and Perion Loop, not a separate product and not a separate price. The language the system is controlled with does not get sold back to the owner as an add-on.

## Roadmap

- Wire Loop gesture events into the perion-voice action pipeline, so tap confirm and wrist turn dismiss resolve voice proposals in running code.
- Add a gesture recognition simulator: scripted motion inputs, recognized gesture out, with tests for every conflict rule in this spec.
- Field tune the timing windows with real wearers, and publish the accessibility defaults that result.
- Extend toward perion-sdk, where third party apps will declare which core gestures they use, and no others, under the same conflict rules.

## Status

Specification, first slice. The full core vocabulary, conflict rules, accessibility commitments, and OS action map are defined in this repository. Concept and early prototype stage, built in public by McNealy Technologies.

## About

Perion Gesture is the gesture system of the Perion post-phone system, by Sherod McNealy, founder of McNealy Technologies, Charlotte, NC. See post-phone-os for the founding document, perion-loop for the wrist band this language runs on, and perion-voice for the working voice prototype these gestures confirm and dismiss.
