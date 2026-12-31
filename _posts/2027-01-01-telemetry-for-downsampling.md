---
title: Design Telemetry for Downsampling
description: Embedded systems can't store every telemetry sample. Ways to downsample and still know what happened.
date: 2027-01-01
layout: default
---

# Design Telemetry for Downsampling

<figure class="hero">
    <img src="/assets/the-horse-in-motion-robert-b-menschel-1878.jpg" alt="The Horse in Motion, a grid of twelve silhouettes of a rider on a galloping horse" />
    <figcaption>
        <em>The Horse in Motion</em> by Eadweard Muybridge, 1878. National Gallery of Art, Washington, Robert B. Menschel Fund. <a href="https://www.nga.gov/artworks/206147-horse-motion">nga.gov</a>
    </figcaption>
</figure>

Small systems are constrained by their resources to the extent that it is not possible to store or transmit every single telemetry sample. This is a core challenge of embedded systems: you must constantly be making a tradeoff between temporal resolution and memory depth.

Consider this [autonomous farming robot](https://fluxrobotics.ai/): it saves farmers money by detecting weeds with high-resolution cameras, dosing the minimum amount of pesticide needed to effectively manage the weeds in their paddocks. While it does this, its sensors emit tens of gigabytes of data per day, far too much to all be sent over the internet or even stored on disk for long. Encoding and compression can only get us so far, so we have to make a tradeoff somewhere—let's make it count.

# Downsampling

The [Nyquist-Shannon](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem) sampling theorem will tell us that we need to sample rate of at least $2f_{max}$ (samples per second) in order to avoid aliasing. In practice, sensors like buttons and limit switches tend to have aperiodic brief pulses with fast edges due to their momentary nature. It is easy to miss an event entirely.

As far as signal processing is concerned, putting a low-pass filter in front of this downsampling is a possible remedy. However, it doesn't make much sense for a sample to tell us "0.34 button presses occurred during this sample". We need cures that at least keep the telemetry comprehensible.

![Battery voltage sampled every second, with discarded samples shown in grey and a load transient missed by the recorded samples](/assets/downsampling-battery-voltage.svg)

# Cures

## Event Counting

Here we trade off knowing _when_ something happened for knowing exactly how many times it happened. Every event increments a counter, so no matter how low the sample rate, we at least know how many times something happened in the last window.

And because we only care about increases to this number, counter resets are simple to handle—so long as the resets themselves don't occur at a frequency higher than our sample rate.

![Cumulative button presses sampled once per second](/assets/event-counting-button-presses.svg)

## Summing

Building on event counting, we take real values and trade off knowing _when_ a value happened for knowing exactly how much of it happened over time. We integrate the area under the curve, as the saying goes.

![Distance travelled by a robot over four hours, sampled every 15 minutes](/assets/summing-distance.svg)

## Envelope Detection

In some cases we only care about the bounds of our values—the lowest and highest values seen over a given span. Record the minimum and maximum values seen during the span, and if you care about them, record other statistical results such as the mean and median.

![Minimum and maximum power of a solar-powered robot over a day](/assets/envelope-detection-power.svg)

## Histograms

Analysing the statistical distribution of a signal can be useful for understanding discrete events in the aggregate. A histogram records this by counting how many samples land in each bin—a fixed range of values. Because the bin edges are fixed, histograms from separate windows can be merged simply by adding their bin counts.

![Histogram of solenoid on-time, distributed from 0.1 to 5 seconds](/assets/solenoid-on-time-histogram.svg)

# Events ≠ Samples

Finally, some data is plainly not suited to be stored as samples or to go through any signal processing at all. These are indivisible events that should be stored in a log. This may also be true because of the metadata that needs to be recorded alongside an event. Typically this metadata doesn't compress well in a time-series database so it may make sense to store it in a log search engine with its own semantics around retention, filtering, etc.

# Choosing a Method

For systems working against their constraints, how you record samples is key to retaining useful information after downsampling. It is not something that can be done after the fact; it needs to be considered during the design phase. Which method you choose depends on what you're willing to lose. Count what you need to count, sum what you need to total, record an envelope when you need the limits, and bin into a histogram when you need the distribution. Everything else belongs in a log.
