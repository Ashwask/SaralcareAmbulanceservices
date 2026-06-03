# LinkedIn launch post — draft

**Voice:** Saralcare brand page (or a brand-associated profile). No personal byline. Saralcare-the-publisher speaks.

**Posting account preference:** Saralcare's LinkedIn company page. If reshared from a personal profile, frame as endorsement: "Sharing this — Saralcare just published…"

**Timing:** Tuesday or Wednesday morning IST (best engagement window for civic/healthcare content in India). Avoid Mondays (noise) and weekends (low reach).

**Image:** A clean screenshot of the homepage with the map and freshness badges visible. Avoid stock photos of ambulances.

**Accuracy note (read before posting):** The dataset is currently **seeded from each provider's own published sources** — government pages, provider websites, hospital listings. **No record has been phone-verified yet.** Do not call it "verified." The honest, defensible frame is "open directory, seeded from published sources, phone-verification is the next step — help us call." Every record on the site carries a `source-published` badge until a verification call flips it.

---

## Version A — short (recommended for the brand page)

> **In an emergency, you'll likely only ever hear about one ambulance** — whichever your hospital, your Google search, or your luck routes you to. Across an Indian city there are dozens of providers. You see one.
>
> That's the gap.
>
> Today we're publishing **ambulance.saralcare.com** — an open directory of ambulance providers across India, in one place and on one map.
>
> Government 108 services, private operators (RED.Health, Ziqitza, Dial4242, HelpNow, …), hospital-owned fleets, charitable services, and standalone operators. **54 providers and 25 hospitals across 7 metros and 12 states** so far. Each record shows the 24-hour phone, vehicle type (BLS / ALS / MICU), service area, and hospital affiliations — and links to the published source it came from.
>
> **Honest about where it stands:** every record is currently seeded from each provider's own published sources. **None has been phone-verified yet** — that's the work that starts now, and it's where you can help. Each listing carries a public freshness badge so you always know how fresh the data is.
>
> Free under **CC BY-NC-SA 4.0** for individuals, families, doctors, hospitals (for patient care), journalists, researchers, NGOs, and civic groups. Businesses interested in commercial integration: email ashwinsk@saralcare.com.
>
> This is **information only**. We don't operate or dispatch any ambulance. **Always call 108 first in an emergency.** Full disclaimer: https://ambulance.saralcare.com/disclaimer
>
> If you can call one provider this week and tell us whether the number works, the dataset is the better for it. It's open on GitHub — corrections and PRs welcome.
>
> Why? This layer of the system has no neutral advocate. Hospitals route to whoever pays them. Aggregators only list their own fleets. 108 is opaque on station locations and response times. Patients see one option when fifty exist. We're building the open commons because the gap is real.
>
> 🔗 https://ambulance.saralcare.com
> 🔗 https://github.com/Ashwask/SaralcareAmbulanceservices
>
> #PublicHealth #OpenData #India #CivicTech #Healthcare #EmergencyMedicine

---

## Version B — longer thread (for X / Twitter / multi-post)

**Tweet 1 / hook**
> In an emergency you'll hear about one ambulance. Across an Indian city there are dozens. That's the gap.
>
> Just published: ambulance.saralcare.com — an open directory of ambulance providers across India. Free under CC BY-NC-SA.

**Tweet 2 / why**
> Hospitals route to whoever pays them. Aggregators only list their own fleets. 108 is opaque. Patients see one option when 50 exist. No neutral advocate exists — because every incumbent is forbidden from neutrality by their own incentives.

**Tweet 3 / what's in it**
> 54 providers + 25 hospitals across 7 metros and 12 states. Each record: 24h phone, vehicle type (BLS/ALS/MICU), service area, hospital affiliations — and a link to the published source it came from. Govt 108 + private + hospital-owned + charitable + standalone. All on one map.

**Tweet 4 / honesty**
> Straight about where it stands: every record is seeded from each provider's own published sources. None is phone-verified yet — that's the next step. Each listing shows a public freshness badge so you always know how fresh the data is.

**Tweet 5 / the licence**
> Free for individuals, doctors, hospitals (for patient care), journalists, researchers, NGOs, civic groups. Businesses building commercial products: email ashwinsk@saralcare.com.
>
> No ads. No paid placement. No payments from listed providers.

**Tweet 6 / the moat**
> The moat is the freshness contract. Anyone can scrape a directory once. Nobody else picks up the phone every cycle to re-confirm. Public dashboard at /freshness shows the math: source-published → verified → stale → dead.

**Tweet 7 / how to help**
> If you can call one provider this week and tell us whether the number works, you've moved the needle. It's open on GitHub — corrections and PRs welcome. The verified dataset gets built one phone call at a time.
>
> 🔗 ambulance.saralcare.com

**Tweet 8 / the disclaimer**
> Information only. We don't operate or dispatch any ambulance. Always call 108 first in any emergency. We accept no liability for outcomes of relying on this data — see the disclaimer for the full legal framing.

---

## Pre-launch checklist (the morning of)

- [ ] Site live at https://ambulance.saralcare.com (HTTPS, mobile-render works) — **done, live**
- [ ] GitHub repo public at https://github.com/Ashwask/SaralcareAmbulanceservices with all licenses, FAQ, contributing guide, full data files — **done, public**
- [ ] All records render with their published source visible
- [ ] No record labelled "verified" anywhere in the copy until verification calls have actually flipped it — the post and the site say "seeded from published sources"
- [ ] Disclaimer + takedown process linked from every page
- [ ] No personal byline anywhere — footer reads "Saralcare ambulance directory project"
- [ ] `ashwinsk@saralcare.com` mailbox monitored; a manual response in <4h preferred for first 72h
- [ ] **Disclaimer + takedown reviewed by a lawyer** (~₹3-5k for 1h review) — this publishes emergency-medical data; do this *before* posting
- [ ] One independent reviewer (journalist or civic-tech peer) has seen the methodology and is OK to be named/linked if asked
- [ ] LinkedIn post written, slept on, edited cold the morning of
- [ ] Image asset ready (homepage screenshot showing the map, 1200×630, OG-tagged)

## Post-launch first 72 hours

- Respond to every comment, GitHub issue, and email within ~4 hours.
- Monitor for takedown requests; treat them as priority (acknowledge ≤24h even if the full response comes later).
- Watch for journalists picking up the story; offer the affiliation graph to any healthcare reporter.
- Don't engage with bad-faith critics; let the dataset and the sourcing speak.
- Capture: any provider/aggregator response, any hospital response, any commercial inquiry. Log these privately.

## Post-launch first week

- File the first RTI (the staged plan kicks in).
- Verification calls: aim for 30+ records flipped from `source-published` to `verified`.
- Write a short follow-up post about the first verification calls — what surprised us, what we got wrong, what providers told us.

## Post-launch first month

- File RTI-2.
- 80+ records verified across the launch cities.
- First external contribution merged.
- One journalist or civic-tech peer publicly cites or links the dataset.
- Begin scaling planning: which cities to deepen, which volunteer model.
