How to set up your cylinders once, log them on dives in any configuration (single, twin set, sidemount, stages and deco, rebreather), handle rented cylinders, and pair cylinders with regulators and transmitters.

**Contents**

1. [Tank presets and defaults](#1-tank-presets-and-defaults)
2. [Your own cylinders as equipment](#2-your-own-cylinders-as-equipment)
3. [Cylinder passports and fills](#3-cylinder-passports-and-fills)
4. [Twin sets](#4-twin-sets)
5. [Rented cylinders](#5-rented-cylinders)
6. [Logging cylinders on a dive](#6-logging-cylinders-on-a-dive)
7. [Configurations: single, twin set, sidemount, stages, rebreather](#7-configurations)
8. [Gas switches](#8-gas-switches)
9. [Pairing a cylinder with a regulator](#9-pairing-a-cylinder-with-a-regulator)
10. [Pairing a cylinder with a transmitter](#10-pairing-a-cylinder-with-a-transmitter)
11. [Linking a dive's cylinder to one you own](#11-linking-a-dives-cylinder-to-one-you-own)

## 1. Tank presets and defaults

A preset is a cylinder size you pick by name instead of typing volume, working pressure and material. Go to **Settings > Manage > Tank Presets**.

<img width="800" alt="Tank Presets" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-01-tank-presets.png" />

- **Default Tank:** the starred preset is used for the first cylinder of every new dive. Tap the star next to any preset to make it the default (AL80 out of the box).
- **Also apply to imported dives:** fills in missing cylinder details on dives downloaded or imported without them, using the default preset.
- **Default start pressure** (200 bar out of the box): used on new cylinders, and on imported cylinders that arrive without a start pressure.
- **Custom Presets:** your own sizes. Add one with **Add tank preset**, or from a dive's cylinder with **Save as preset**. Edit or delete with the pencil and bin.
- **Built-in Presets:** AL30 Stage, AL40, AL40 Stage, AL63, AL80, AL100, HP80, HP100, HP120, LP85, Steel 10L, Steel 12L and Steel 15L. Switch off the ones you never use to hide them from the pickers; the default is always shown.

## 2. Your own cylinders as equipment

If you own a cylinder, add it to **Equipment** so the app can track its fills, inspections and the dives it has done.

1. Open **Equipment** and tap **Add Equipment**.
2. Choose the type **Tank** and give it a name (for example "Steel HP100" or "Double HP100s").
3. Fill in what you know, then tap **Save**.

<img width="604" alt="A cylinder's fields" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-02-owned-cylinder-fields.png" />

The fields for a cylinder:

- **Volume** and **Working pressure.** Each has its own unit next to it (L or cu ft, bar or psi), so you can type the numbers as stamped on the cylinder. A volume in cu ft means the rated gas capacity, as US cylinders are sold.
- **Material:** Aluminum, Steel or Carbon composite.
- **Valve:** DIN, Yoke (INT) or Convertible.
- **Cylinder use:** Breathing gas or Suit inflation (an argon bottle).
- **Worn as:** Back mount, Twin set, Sidemount, left, Sidemount, right, or Stage. This sets where it is drawn on the diver figure and the role it takes on a dive (see [Twin sets](#4-twin-sets)).
- **Last visual inspection** and **Last hydrostatic test:** the dates the service clocks count from.
- **Identifier** (your own mark, such as a painted number), **Serial Number**, **Color**, **Buoyancy**, **Dry weight**, brand and model.

<img width="604" alt="Worn as" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-03-worn-as.png" />

Once saved, the cylinder's page shows cards no other gear has:

<img width="604" alt="A cylinder's page: passport, twin set, service clocks and exposure" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-04-cylinder-item-cards.png" />

- **Cylinder passport:** the current fill and a link to the full passport (next section).
- **Twin set:** whether it is paired with another cylinder.
- **Service clocks:** **Hydrostatic test** (every 5 years) and **Visual inspection (VIP)** (every year) are added for you and turn red when overdue. Add an **O2 clean** clock with **Add clock** if you use the cylinder for high-oxygen mixes. Record work with **Log service**. Service reminders are under **Settings > Notifications** on iPhone and Android.
- **Exposure:** how many dives and hours the cylinder has done, including salt-water hours, cold dives and deep dives.

## 3. Cylinder passports and fills

Every cylinder you own has a passport: its specification, service history and every fill. Tap **Open passport** on the cylinder's page.

<img width="800" alt="A cylinder passport" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-05-passport.png" />

- **Cylinder:** volume, working pressure, material, the free gas it holds when full, and its buoyancy empty and full.
- **Service:** hydrostatic test, visual inspection and O2 cleaning (**Track O2 cleaning** to start that clock).
- **Current fill** and **Fill history**. Tap **Log a fill** and enter **Filled on**, **Time**, **O2 (%)**, **He (%)**, **Fill pressure**, **Gas temperature**, **Fill station**, **Analyzer** and **Notes**. A fill above the working pressure warns you first. The history also counts fills since the last hydrostatic test.
- **Trips:** the trips the cylinder was packed for. **Pack for a trip** adds it to a trip's cylinders.
- **Tag:** a code that identifies the cylinder. **Print label** prints a sticker with a QR code. On iPhone and Android, **Write NFC tag** writes it to an NFC sticker, and **Link an existing tag** uses one that is already on the cylinder. After logging a fill you are offered to write it to the tag too.

<img width="800" alt="The passport's fill history and tag" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-06-passport-tag-and-fills.png" />

To read a tag, use **Scan a tag** in the Equipment list's menu (camera on iPhone, Android and Mac; NFC on iPhone and Android). Your fills can be exported under **Transfer > CSV** as **Cylinder fills**.

## 4. Twin sets

There are two ways to record doubles, depending on how you own them.

**Manifolded doubles you treat as one unit.** Add them as one Tank item with the combined volume and set **Worn as** to **Twin set**. A dive cylinder picked from it gets the **Twin Set** role automatically, and a transmitter paired with it defaults to Twin Set too.

**Two single cylinders you sometimes band together.** Keep each as its own item and pair them, so each keeps its own passport, fills and service dates.

1. Open one cylinder, unlock it (the lock at the top), and on the **Twin set** card tap **Link to a twin set partner**.

<img width="800" alt="The Twin set card" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-07-twin-set-card.png" />

2. Pick the other cylinder and the date they were paired (**Paired since**). Only cylinders that can be a partner are listed. You are warned about **Different working pressures** and about overlapping pairings: a cylinder can be in one twin set on any day.

<img width="650" alt="Choosing the partner" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-08-twin-set-partner.png" />

3. Tap **Save**.

What the pairing does:

- **Fills:** **Log a fill** shows **Both cylinders in the twin set (partner)**, so one fill is recorded on both. Editing or deleting a shared fill asks whether to apply it to both.
- **Dives:** choosing either cylinder for a dive asks **Use the twin set?** with **Twin set (A + B, volume)** or **Just A**. The pair is logged as one Twin Set cylinder with the combined volume and the lower working pressure, and the dive counts on both cylinders.
- **Changes over time:** **Replace partner** swaps the other cylinder, **Unlink** ends the pairing on a date (**Unlinked on**), and **History** lists past pairings. **Delete pairing** removes one made by mistake; fills and dives are not changed.

## 5. Rented cylinders

There is no need to add a rented cylinder to your equipment. Pick whichever of these fits how you dive:

**A one-off rental.** Just log the cylinder on the dive (section 6) with a preset such as AL80. If you rent the same size often, make a custom preset for it.

**A shop you return to.** Each dive center has a **Rental gear** section for notes about its gear. On the dive center's page, tap **Add rental note** and record the **Gear type**, **Label or number**, **Size**, whether it **Worked** or should be avoided, any **Extra lead needed**, and a **Note**. For a tank you can also record its **Actual capacity** (a "12 L" rental is often 11.1 L).

<img width="800" alt="Rental gear notes on a dive center" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-09-dive-center-rental-gear.png" />

The next time you log a dive with that center, the dive's Details show **Last time at** the center, with **Apply last dive** to copy the cylinders and weights you used there.

**A trip with a stack of rental cylinders** (a liveaboard, a week of shore diving). Open the trip, go to **Gear**, tap **Add** and choose **Rental cylinders**. Enter **How many**, the **Cylinder type** and a **Label prefix** for numbering them. The trip's **Cylinders** list shows each one with its gas and pressure.

<img width="800" alt="A trip's rental cylinders" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-10-trip-cylinders.png" />

**Open board** tracks them through the trip, with **Board**, **Ledger** and **Record** views and the actions **Fill**, **Fill several**, **Adjust** and **Log dive**. A fill records what you ordered and what you analysed, the operator's bottle number and the cost. On a dive, the cylinder's **Trip cylinder** field links it to one of these. Your own cylinders can go on the same board with **Pack for a trip**.

**A shop cylinder with a Submersion tag.** Scanning it shows the cylinder and how many times you have used it, with **Use on a dive** or **Add to my gear**.

## 6. Logging cylinders on a dive

Open the dive, tap the lock at the top to unlock it, then tap the **Cylinders** card.

<img width="377" alt="Editing a dive's cylinders" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-11-dive-cylinders-editor.png" />

- **Dive Mode:** **OC** (open circuit), **CCR**, **SCR** or **GAUGE**. Gauge dives have no cylinders.
- **Tanks:** one row per cylinder. Tap a row to open it, **Add Tank** for another, **Apply configuration** to load a saved set of cylinders (below).

Each cylinder has these fields:

<img width="315" alt="One cylinder's fields" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-12-dive-tank-editor.png" />

- **Tank Preset:** your own cylinders are listed first, then your custom presets, then the built-ins.
- **Role:** what the cylinder was for (next list).
- **Volume**, **Material** and **Working P**, filled in by the preset. **Save as preset** keeps a size you typed.
- **Trip cylinder:** on a trip with rental cylinders, which one this was.
- **Regulator**, and **Add regulator** for a second (section 9).
- **Gas Mix:** tap **Air**, **EAN32**, **EAN36**, **EAN50**, **Oxygen**, **Tx 21/35** or **Helitrox 25/25**, or type **O2** and **He**. N2 is worked out for you, and **MND** appears for trimix. The MOD and MND are shown under the mix.
- **Start Pressure** and **End Pressure**.
- **Breathed at the surface:** minutes you breathed from it before descending, so gas use isn't overstated. Shown on cylinders without a transmitter.

The buttons at the top of each cylinder: **Fill from my cylinders**, **Scan a cylinder tag**, and remove.

The roles:

<img width="340" alt="The Role list" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-13-tank-roles.png" />

**Back Gas**, **Twin Set**, **Hydrotank**, **Stage**, **Deco**, **Bailout**, **Sidemount Left**, **Sidemount Right**, **Pony Bottle**, **Diluent**, **O₂ Supply** (sets 100% oxygen) and **Suit Inflation**.

**Fill from my cylinders** picks one of your own cylinders, copies its size and latest fill into this cylinder, and adds it to the dive's equipment. Cylinders due for inspection are flagged in the list.

<img width="642" alt="Fill from my cylinders" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-14-my-cylinders.png" />

**Apply configuration** loads a saved set of cylinders in one go, such as "Doubles with two stages" or a rebreather's diluent, oxygen and bailout. Saved configurations live under **Cylinder configurations** (from a rebreather's Equipment page or the planner) and can be part of an equipment set. If the dive already has cylinders, you are asked before they are replaced.

<img width="372" alt="Apply configuration" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-15-apply-configuration.png" />

Tap **Done** to close a cylinder, then **Save** at the top.

## 7. Configurations

| You dived | Log it as |
| --- | --- |
| A single cylinder | One cylinder, role **Back Gas** |
| Doubles | One cylinder, role **Twin Set**, with the combined volume. Picking a paired twin set (section 4) does this for you. |
| Sidemount | Two cylinders, **Sidemount Left** and **Sidemount Right** |
| Stages or deco bottles | Your back gas or twin set, plus one cylinder per bottle with role **Stage** or **Deco** and its own mix and pressures |
| A pony bottle | An extra cylinder with role **Pony Bottle** |
| A drysuit argon bottle | An extra cylinder with role **Suit Inflation** |
| A closed-circuit rebreather | **Dive Mode CCR**, then cylinders with roles **Diluent**, **O₂ Supply** and **Bailout** |

On a rebreather dive, choosing **CCR** (or **SCR**) adds **CCR Settings** for setpoints, the diluent, the scrubber and the loop volume. The dive page then shows the gas each cylinder used and its **Loop use** rate:

<img width="765" alt="A rebreather dive's cylinders" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-16-ccr-cylinders.png" />

A **Hydrotank** (a cylinder that measures pressure for buoyancy rather than breathing) is shown but not counted as gas used.

Insights uses the roles to sort your dives by configuration (single backmount, twin backmount, sidemount, rebreather, with stages or deco gas). If older dives logged doubles as two Back Gas cylinders, the **Tank configuration** card in Insights spots them and offers to mark them as twin sets. The dive list's filter can also pick dives by **Tank configuration** and **Tank extras**.

## 8. Gas switches

With more than one breathing cylinder, the **Gas switches** list under the cylinders records when you changed gas. Deco, tissue loading and the gas used per cylinder follow these switches.

<img width="372" alt="Gas switches" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-17-gas-switches.png" />

- The first line says which cylinder you started on.
- Each switch has a **Time**, a **Depth** and **Switch to**. The graph button next to the time (**Pick on profile**) lets you choose the moment on the dive profile.
- With transmitter data, the app suggests switch times where a cylinder's pressure **Started dropping at**, and can **Fill in** all the switches from the cylinder pressures.
- **Add Switch** adds another; the minus button removes one.

## 9. Pairing a cylinder with a regulator

Regulators are paired per dive, on each cylinder:

- Choose the **Regulator** on the cylinder (section 6). For doubles with two first stages, or a stage with its own regulator, tap **Add regulator** for **Regulator 2**.
- Choosing a preset fills in the regulators you last used with it, so a regular setup only needs picking once.
- Retired and sold regulators are hidden; **Show retired and sold regulators** brings them back for old dives.

There is no fixed regulator-to-cylinder link in Equipment, because the same regulator often goes on different cylinders. If you always dive the same cylinders, save them as a cylinder configuration and use **Apply configuration**.

## 10. Pairing a cylinder with a transmitter

An air-integrated transmitter tells your dive computer the cylinder's pressure. Pair it once, and every download puts its pressure on the right cylinder with the right role.

Each transmitter is an Equipment item. Open it from **Settings > Manage > Transmitters** (or from Equipment).

<img width="800" alt="A transmitter's page" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-18-transmitter-item.png" />

Its **Transmitter** section shows its serial and the **Cylinder from gear** it is paired with, with **Set up**, **Add serial or channel** and **Apply to existing dives**. Battery reminders appear at the top.

Tap **Set up**:

<img width="800" alt="Setting up a transmitter" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-19-transmitter-setup.png" />

- **Transmitter serial:** as the computer reports it. If your computer reports no serial, choose the **Dive computer** and the **Channel** (T1, T2...) instead.
- **Role:** the role its cylinder takes on a dive (Back Gas, Twin Set, Sidemount Left, Bailout, Diluent and so on).
- **Cylinder from gear:** the cylinder this transmitter reports pressure for. Or give a **Tank Preset**, **Volume**, **Working P** and **Material** if the cylinder isn't one of yours.

What happens on download: the app matches each cylinder by the transmitter's serial (or computer and channel), then sets its role, links it to your cylinder and fills in the size and material if the computer didn't report them. It never changes the gas mix or the pressures the computer recorded. **Apply to existing dives** does the same for dives you downloaded before setting the transmitter up.

On a dive, the cylinder shows **Transmitter** and its serial. If a transmitter isn't set up yet, **Assign transmitter** sets it up from there. If pressures landed on the wrong cylinder, **Reassign pressure series** swaps them between cylinders or moves them to another. The data quality checks also catch common mix-ups, such as a rebreather bailout read as the oxygen supply (**Use as bailout**).

## 11. Linking a dive's cylinder to one you own

A dive's cylinder can be linked to one of your own, so the dive counts on that cylinder's page. The transmitter pairing does this for you; you can also do it by hand from the dive page:

<img width="375" alt="A dive's cylinders" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-20-dive-cylinders-card.png" />

Unlock the dive and tap **⋯** on a cylinder:

- **Link to a cylinder I own** links it to one of your cylinders.
- **Add to my gear** creates a new cylinder in Equipment from it, for a cylinder you have just bought.
- **Unlink cylinder** (on a linked one) removes the link.

<img width="375" alt="Cylinder options" src="https://raw.githubusercontent.com/wiki/submersion-app/submersion/images/cyl-21-cylinder-options.png" />

After a download, the app may also offer **Add cylinders to your gear** to review the cylinders it found that aren't in your equipment yet.

The dive page shows, for each cylinder: its start, end and used pressure, role and size, the gas used, SAC and RMV, MOD and MND, the transmitter, and (on rebreather dives) the loop use.
