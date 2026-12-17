# Source evidence: Morningstar correspondence, December 16, 2026

Jeremy's questions and Morningstar's technical reply (signed "Ferman"), copied from the Gmail thread "Technical Questions – Two ML10Xs and MC6 Pro Integration". Quoted repeats and two thank-you messages are omitted; email addresses are not included. The Gmail thread is the original.

## Questions (Jeremy, 2026-12-16T02:42Z)

Hello Morningstar Support,

I'm building a MIDI-controlled live rig around your equipment and have a
few technical questions to ensure I set everything up correctly. This is
lengthy; please don't hate me.

Here's what I'm working with:

   -

   Morningstar MC6 Pro
   -

   Two Morningstar ML10X loop switchers
   -

   Dunlop DVP4 expression pedal
   -

   MIDI-controlled guitar effects
   -

   Ableton Live 12 Suite (for song-specific automation)
   -

   Boss IR-2
   -

   Behringer WING Rack

The first ML10X handles mono gain, dynamics, and experimental processing,
which I call "Mono Forge." The second ML10X handles stereo modulation,
granular effects, delay, and reverb, which I call "Atmosphere."

My main goal is to do the heavy lifting in programming beforehand so I can
spend more time playing and less time tap dancing during live shows.

*1. Advanced Parallel Routing*

I'm considering an advanced routing setup using an Alexander Syntax Error 2
with independent wet and dry outputs.

Proposed wiring:

   -

   C-Ring Send → Syntax Error 2 input
   -

   Syntax Error 2 wet output → C-Ring Return
   -

   Syntax Error 2 dry output → E-Ring Return
   -

   E-Ring Send left disconnected

I'd like to run each return through different distortion loops before
merging them into a single output feeding the Boss IR-2.

Could you confirm:

   -

   Can an Advanced preset use the E-Ring Return independently without its
   send connected?
   -

   Can both returns be routed independently through other loops before
   merging?
   -

   How much attenuation is applied when merging two signals?
   -

   Are there any headroom, impedance, phase, or polarity issues to watch
   out for when merging independently processed signals?
   -

   Would you recommend using the pedal's dedicated wet/dry outputs or the
   ML10X's native splitting instead?
   -

   Can a mono signal be split, processed independently, and sent to
   separate left and right outputs without being summed?

*2. Simple and Advanced Mode Operation*

   -

   Does the current stable firmware allow individual loop bypass via MIDI
   CC in Advanced mode?
   -

   Are there any known issues when switching between Simple and Advanced
   presets during a performance?
   -

   Are there noticeable differences in switching speed, muting duration, or
   audible artifacts between the two modes?
   -

   Can individual loops retain their current state when changing routing
   presets?
   -

   Are there any spillover limitations for delay and reverb when using
   Advanced mode?
   -

   Are there any upcoming firmware improvements planned for Advanced mode
   that might benefit this type of setup?

*3. Multiple ML10X Integration*

With two ML10X units controlled by one MC6 Pro:

   -

   What's the most reliable way to distribute MIDI between the devices?
   -

   Is there a recommended delay or order for Program Change messages when
   recalling presets on both ML10X units?
   -

   Can both units report their current preset and loop states back to the
   MC6 Pro?
   -

   Can the MC6 Pro switch indicators accurately reflect actual loop states
   across both units, even after receiving external MIDI commands?
   -

   Can both units maintain independent routing configurations while sharing
   MIDI clock and control messages?
   -

   Are there any other limitations or considerations when controlling two
   ML10X units from the same controller?

*4. Ableton Live and External MIDI Automation*

Ableton Live will handle song-specific routing, pedal presets, and
parameter changes, while the MC6 Pro remains my main floor controller.

   -

   What's the best way to let both Ableton and the MC6 Pro control the
   ML10Xs without creating MIDI feedback loops or conflicting states?
   -

   Can incoming external MIDI commands update the MC6 Pro's preset and
   toggle states?
   -

   Are there recommended limits on MIDI message frequency or the number of
   commands sent in quick succession?
   -

   Is there a recommended message order when changing ML10X routing, pedal
   presets, and effect bypass states together?
   -

   Can the MC6 Pro filter or selectively pass through incoming MIDI
   messages?

*5. Expression Control*

I plan to use the DVP4 connected to the MC6 Pro to control multiple MIDI
effects.

   -

   Can a single expression pedal send different CC numbers, value ranges,
   and sweep directions across multiple MIDI channels simultaneously?
   -

   Are there any limitations that would make it worthwhile to incorporate
   my second expression pedal, a Boss EV-30?
   -

   Can expression assignments change automatically with song-specific
   presets?
   -

   Can expression values be transmitted automatically on preset recall, or
   only after physically moving the pedal?
   -

   How can I prevent sudden parameter jumps when changing expression
   assignments during a set?

*6. Reliability and Failure Recovery*

   -

   What happens to the active audio routing if MIDI communication drops?
   -

   What happens to the audio signal if an ML10X loses power?
   -

   Does the ML10X automatically restore its last active configuration after
   a power cycle?
   -

   Can I program the MC6 Pro to restore a baseline configuration across
   both ML10X units and connected MIDI pedals with a single emergency command,
   independently of Ableton?
   -

   Do you have any recommended firmware versions, backup procedures, or
   best practices for a rig like this?

I realize that's quite a few questions, but I'd rather get the foundations
right before spending a lot of time programming everything.

If there are any features or routing tricks I might be overlooking, I'd
love to hear about them.

Thanks for the help!

Jeremy

## Reply (Morningstar Engineering, 2026-12-16T09:19Z)

Hi Jeremy,  Thank you for reaching out to Morningstar Engineering! No hate at all, and It's great to see a rig planned this carefully. We are glad to clarify your concerns below in the same order: 1. Advanced parallel routing E-Ring Return without its Send: Yes. In Advanced mode, you connect nodes freely, so you can use the E-Ring Return as a source with nothing on the E-Ring Send. Our mono send / stereo return guide uses a return with its send left unconnected in the same way. Independent returns, then merge: Yes. Advanced presets let you split and merge freely, so each return can feed its own chain of loops before they merge. Attenuation: Merged signals are averaged, so each source sits at 50% (about 6 dB down). The Output node has two connectors, and wiring branches to separate connectors sums them instead, which keeps level. Headroom, impedance, phase:  Inputs and returns are 1 MΩ, and sends and outputs are about 100 Ω. All are buffered. Maximum input is 4 Vpp on 9V and 10 Vpp on 18V, so run 18V if your distortions are hot, especially if you sum. There is no phase inverter. If a distortion or the wet path inverts polarity, or the wet path has latency, merging can cancel or comb-filter. An external polarity inverter fixes the former. Vintage-style fuzzes can sound different behind a buffer. Dedicated wet/dry outputs or native split: Both work. The ML10X buffers every input and output, so it can split a signal without degradation. If you take the dry path from an ML10X split instead of the pedal's dry output, you save one return connector. Either way, the ML10X can't adjust the mix when merging, because merged signals are averaged. Any blend has to be set on the pedal's own level controls or with an external mixer. Mono split to separate L and R: Yes. Route each branch to its own Output node (Output Tip and Output Ring), and they stay independent. Averaging or summing only happens when branches feed the same Output node. 2. Simple and Advanced modes Loop bypass by CC in Advanced mode: In the current stable firmware, loops can only be engaged/bypassed in Simple presets. The v1.2 beta firmware adds engage/bypass in Advanced presets, and also Cut/Restore of a loop's output through the ML10X message type. It's largely stable but still in beta. Switching between Simple and Advanced presets: Modes are per preset and can be mixed. As of now, there are still no confirmed or published issues with switching between them live. Speed, muting, artifacts: In our testing, we haven't noticed any difference in switching speed, muting duration, or audible artifacts between Simple and Advanced presets. The ML10X has Mute, Unmute, and Toggle Mute CCs (7, 8, 9), which you may want to test for covering preset changes. Some users report pops when a pedal is engaged, which can come from the pedal itself, so please check with your own pedals. Keeping loop states across presets: The v1.2 beta adds "Loop Bypass Persist" under Controller Settings. With it on, loop states don't change on preset changes, only through CC or ML10X messages. Spillover in Advanced: Spillover isn't automatic in Advanced presets, and the per-connector spillover settings don't apply there. You build the trail into the destination preset: keep the delay/reverb loop connected to the second connection point on the Output node so its tail carries over. Upcoming firmware: We can’t promise a date yet as it is a work in progress, and it’s still in Beta, but you can follow it on our forum: https://forum.morningstar.io/t/13435 3. Multiple ML10X Integration Distributing MIDI: MC6 PRO MIDI DIN Out > ML10X #1 MIDI In, then ML10X #1 MIDI Thru > ML10X #2 MIDI In. Give each unit its own MIDI channel for PC and CC, and its own Device ID for the ML10X message type. PC order and delay: Send a Change Bank CC before the PC when the preset is in another bank. The MC6 PRO's "MIDI Send Delay" should normally stay at 0. Raise it only if a device misses messages. State feedback: the ML10X has MIDI In and Thru only, so it can't report its preset or loop states back to the MC6 PRO. The MC6 PRO's indicators show its own toggle states. Independent routing with shared clock: Yes. Each unit stores its own presets and responds only to its own channel or Device ID. Limitations & considerations: Loops can only be reordered within the ML10X they're connected to. To cross between units, patch a loop on one ML10X to the input/output of the other. Also, each unit is edited in its own editor session. Most importantly, don't leave USB connected live because of ground loops.  4. Ableton Live and the MC6 PRO Avoiding feedback loops: Use the MC6 PRO's MIDI Thru Settings Matrix (Controller Settings) to choose exactly which input-to-output pathways relay MIDI. For example, pass Ableton's USB MIDI out to the DIN output feeding the ML10Xs, but not back to USB. Incoming MIDI updating the MC6 PRO: Yes. Incoming PC changes banks. CC#2 and CC#3 engage or disengage preset toggles, and CC#10–33 engage presets. Set the MC6 PRO's receive channel so it doesn't react to messages meant for other devices. Standard DIN MIDI is slow, so batch carefully. Raise MIDI Send Delay or add a Delay message if something drops messages.  Message frequency: The MC6 PRO has a MIDI Send Delay setting for devices that can't keep up. Raise MIDI Send Delay or add a Delay message if something drops messages.  Message order: ML10X bank and preset first, then loop states, then other pedals' presets, then CCs and expression. Filtering: Yes, via the MIDI Thru matrix controls which ports relay. 5. Expression One pedal driving many messages: Yes. One expression preset holds up to 32 messages on PRO models. Each message has its own channel and CC.  Second pedal (EV-30): The MC6 PRO doesn't require one. A single pedal can drive many messages, each with its own CC, channel, range and direction, and assignments can change per bank or per switch. It's worth adding only if you want two independent sets of parameters under your feet at the same time, or want to avoid remapping the DVP4 mid-song. It uses one of the four Omniports, which are shared with TRS MIDI out and aux switches, and it needs its own calibration. Song-specific assignments: Yes. Expression presets are per bank, and a switch preset can use Select Expression Message or Remap Expression Pedal. Values on preset recall: Expression messages only send when the pedal moves. A "Send CC on Engage" message sends a fixed value, and a switch CC set to "Use Value from Expression" sends the pedal's current position. Avoiding jumps: v3.14.0 adds Expression Catchup, which you enable per CC number in the expression preset 6. Reliability If MIDI drops, the ML10X stores its presets on the unit and stays on the current preset until it receives another message. If an ML10X loses power, the audio path is fully buffered and needs DC power, and the buffers can't be bypassed. Expect no signal through that unit until power returns. Restoring the last configuration after a power cycle: No, the Morningstar ML10X does not automatically restore its last active preset after a power cycle. Instead, it always boots up to Bank 1, Preset 0 (B1P0) by default. Emergency baseline: Yes. One MC6 PRO switch can send up to 32 messages: ML10X select-preset to Omni, loop states, and your pedals' presets. It is independent of Ableton. Copy it to every bank, and put it on Long Press so it can't fire by accident. Bank Presets can send a baseline on entering a bank. Best practices: Use stable firmware for gigs. Before any firmware update, back up the MC6 PRO (Editor > Controller Backup > All Banks) and each ML10X (backup/restore in the ML10X editor). Don't leave a USB cable connected to the ML10X live, because it can cause ground-loop noise. Hope this helps you build the foundation! Best regards, Ferman
