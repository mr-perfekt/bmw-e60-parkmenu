# bmw-e60-parkmenu

The parking menu of later BMWs, with buttons for the camera, brightness, contrast,
guide lines and distances, on an E60-generation car with the CIC head unit. The
CIC's software for the E60 has had it all along; the car never opens it. **Works in
one car so far;** what is tested and what is not is listed under "Status".

![The parking menu beside the PDC's picture](docs/parkmenu.png)

*The CIC's own software in an emulator, with this plugin. Not a photo of a car.*

![The parking menu with a rear view camera in a car](docs/camera-car.jpg)

*Version 0.3 in the first car, with a camera on a `TRSVC`, BMW's camera unit of the E70.
The guide lines and the yellow obstacle box are part of the camera unit's picture, the
CIC does not draw them. With this unit the picture goes black after about five seconds,
see [what is in the way](#a-trsvc-in-an-e60-what-is-in-the-way). The camera is not mounted
yet, so it looks at a harness. Photo by the car's owner.*

What works now: the car's own PDC, shown in that menu. It opens when the PDC
switches on and closes when it switches off, as the car's own page does.

New, and **seen in one car with a camera:** the menu opens a window for a rear view
camera on one of the CIC's composite inputs, in reverse or with the camera button.
Brightness and contrast can be set. See "A camera" below.

What does not work: **the buttons for guide lines and distances.** They are meant for
BMW's own camera units, such as the `TRSVC`, which draw these lines themselves. With a
`TRSVC` they do nothing either: an E60's CIC does not pass them on. That and what else
such a unit misses in an E60 is listed [below](#a-trsvc-in-an-e60-what-is-in-the-way).

Use it at your own risk, and only if you can bring a CIC back on your own: keep
the flash backup the stick makes, and have a way to write it back.

## What the car needs

- An E60, E61, E63 or E64 with factory PDC. Tried with four sensors front and
  four rear.
- A CIC with the HmiMain build `B1107-501-1121A`. On any other build the plugin
  does nothing.
- The coding below.

## Coding

All in the CIC:

| Parameter | Value | What for |
|---|---|---|
| `REMOTE_HMI` | `aktiv` | Without it the CIC loads no plugins at all. |
| `MACRO_L6_PARKMENU` | `aktiv` | The parking menu in place of the car's own PDC page. |
| `MACRO_PDC` | `aktiv` | Is on already in a car with PDC. |
| `MACRO_PDC_TOPVIEW` | `nicht_aktiv` | On, it keeps a place for side cameras, which these cars do not have. |
| `PDC_DIRECTION` | as you like | `horizontal`: one car, lying. `vertikal`: upright, with a large picture of the end you are driving towards. |

![The upright picture, forwards and in reverse](docs/parkmenu-upright.png)

*`vertikal` in the emulator: above driving forwards, below in reverse.*

**Install the plugin first, then code `MACRO_L6_PARKMENU`.** The CIC has either
its own PDC page or this menu, never both. With the option coded and no plugin,
nothing opens any more when the PDC switches on. To go back, code
`nicht_aktiv`: the car's own page returns, with or without the plugin.

Leave the CIC's gateway data as they are. Those of an E70 or E89 bring the
menu's messages, but lack others that an E60 needs, its own PDC among them.

The install stick only reads the first three options and writes them to
`PRKLOG.TXT`; it changes no coding.

## Install and remove

1. Take a FAT32 stick (the CIC does not read exFAT) with at least 200 MB free.
   Unpack `bmw-e60-parkmenu-0.3-install.zip` from the releases into its root:
   `copie_scr.sh` and the folder `PRK` lie at the top.
2. Switch the ignition on, better start the engine, and wait until the CIC is
   fully up. Then put the stick in. **Nothing shows on the screen, and the first
   time it takes minutes:** the stick copies the whole flash before it installs
   anything. **Leave it in until the CIC restarts by itself**, and take it out
   after that. Pulled out earlier, it has installed nothing.
3. Code the car, see above.
4. Nothing opens? Look at `PRKLOG.TXT` on the stick. It has to say
   `installed ParkingMenu.so`. If it ends at `copying /dev/fs0`, the copy was
   cut off and the plugin is not in the car: do step 2 again. If it is
   installed, put the stick in once more, for the plugin's own log,
   `PRKPLUGIN.TXT`.

To remove the plugin, code `MACRO_L6_PARKMENU` back first, then do the same with
`bmw-e60-parkmenu-0.3-remove.zip`. Its `NOPARK.TXT` always wins: delete that
file from the stick before you install again.

`PRKBACKUP/fs0.img` on the stick is a copy of the whole flash, `/dev/fs0`
(128 MB): with a programmer it restores the unit. It holds the car's data, the
VIN among it, and BMW's software: keep it private.

## A camera

The CIC takes a composite signal (CVBS, called FBAS by BMW) on three inputs. In
reverse, or when you press the camera button, the plugin tells HmiMain that a
camera is there, and HmiMain connects the coded input and opens the window by
itself. The button works in any gear while the PDC is on, so the input can be
tried standing still.

| Parameter | Value | What for |
|---|---|---|
| `MACRO_REARVIEW` | `aktiv` | The rear view camera. |
| `RVC_CIC` | `wert_11`, `wert_12` or `wert_13` | The input, FBAS 1, 2 or 3: pin B4, B3 or B5 by the CIC's own configuration. `wert_255`, no camera, keeps the plugin as it was. |
| `PDC_DIRECTION` | `vertikal` | The upright car beside the picture. |
| `VIDEO_WATCHDOG_REARVIEW` | `nicht_aktiv` | It probably checks that a BMW camera's picture is not frozen. |

![The menu in reverse, with the window for the camera](docs/parkmenu-camera.png)

*In the emulator, in reverse. The window is black because the emulator has no
signal on the video inputs.*

The pins and the numbers were read from the software, not measured. A device that
already shows on the TV input needs the number that `TV` has, if `RVC_CIC` offers
it.

If the window opens and stays empty, read the CIC's fault memory with a diagnosis
program such as INPA, Tool32 (SGBD `CICR`) or ISTA. `C560`, `C561` and `C562` mean
no video or sync signal on FBAS input 1, 2 and 3, so they should tell which
input the CIC listens to.

Guide lines and obstacle boxes are drawn by BMW's camera unit, so another camera's
picture comes without them. Nothing of the next section is about such a camera: a plain
composite signal needs none of it.

### A `TRSVC` in an E60: what is in the way

BMW's data have no `TRSVC` for these cars. In the first car it does give a picture with
guide lines and an obstacle box, but it misses several things there. The reasons
were read from the software of the unit, the CIC and the gateway, and **none of the
ways out has been tried yet:**

| What | Why | Way out |
|---|---|---|
| It stays dark. | It is probably woken by the message `3AF`. An E60's PDC does not send it, and this plugin does not either. | A retrofit box that sends it. |
| **The picture goes black after a few seconds.** | The unit waits for an answer from the CIC, `38F`, and switches the picture off when none comes. A CIC with an E60's gateway data never sends it. | Code `HU_RESP_TIMEOUT_ACT` in the `TRSVC` to `00`: no answer needed. Or something on the K-CAN that sends `38F`. |
| The buttons for guide lines and distances do nothing. | They go out as `38F` and `3AE`, and an E60's CIC sends neither. | None in this plugin. |
| The unit cannot be reached through the OBD plug. | Its diagnosis address is `06`. The gateway (KGM) does not know it and drops the request. | An adapter on the K-CAN itself (100 kbit/s), or the unit on a bench. |
| The guide lines may not fit the car. | BMW's data have camera positions and body measures for the E70, E71, E72 and E84 only. | None known. |

`HU_RESP_TIMEOUT_ACT` is block `3009`, byte `38` (hex), in seconds. BMW's data only have
`0C`, 12 seconds, so `00` has to be written as a raw value, for example with
`NETTODAT.MAN` in NCS Expert. The first car's owner counts about five seconds, not
twelve; why is not known.

**Read the unit before you write to it,** keep its old coding, and make sure that it is
the `TRSVC` that answers: in early cars without a KGM, `06` is the passenger's door.

## Status

**One car so far,** since 2026-12-28, not ours. Its owner reports:

- 0.1: the menu opens and closes with the PDC, the distances are right and on the
  right side, and the PDC beeps.
- 0.3, on 2026-12-29: the camera's window opens with its button, and by itself in
  reverse, also when the PDC was on before. The video of a Raspberry Pi shows in it,
  with the PDC beside it. Brightness and contrast can be set, and the CIC keeps them.
  The buttons for guide lines and distances do nothing, as described above.
- 0.3, on 2026-12-30: the window comes up over CarPlay, and CarPlay is back when it
  closes.
- 0.3, on 2026-12-31: a camera on a `TRSVC` shows in the window, with its guide lines and
  an obstacle box, on the side where the PDC has it too. The picture lasts about five
  seconds, then the window goes black. The three lower buttons do nothing.

Everything else was only tried in an emulator that runs the CIC's own software:

- With the same distances the car and the coloured fields are the same as on the
  car's own page.
- The menu closes with the PDC, and opens again the next time. Leaving it with
  MENU while the PDC is on does no harm.
- With `MACRO_L6_PARKMENU` off the plugin leaves everything alone, and the car's
  own page opens as always.
- The camera's window opens in reverse, and it closes on forwards, with the PDC and
  when leaving with MENU. The camera button opens and closes it at any time.
  Reversing brings a menu back that was left with MENU.
- Brightness and contrast go to the CIC's own video unit.
- With no camera coded nothing of it happens, and the camera button does nothing.

Before it touches HmiMain, the plugin compares the code it uses with what it
knows; if one byte differs, it does nothing. If HmiMain ends soon after the
plugin did something, twice in a row, the plugin stays off until the stick
installs another version; code `MACRO_L6_PARKMENU` back then to have the car's
own page. Its log is `/mnt/hbdebug/parkmenu/plugin.log`.

## How it works

The menu lives on HmiMain's service object `CPxyCANDevicesParkingFunctions`
(MOST block `C0`, instance 3). In later cars the CIC's gateway fills it from the
bus; an E60's gateway has none of these messages. The plugin listens to the
E60's PDC in `CPxyVehicle` and fills the functions itself, as their own message
handlers do.

| Function | Later cars, CAN | From the E60's |
|---|---|---|
| `C22` mode and request to show the menu | `3AF` | `24A`: PDC on or off |
| `C06` which buttons can be used | `3AF` | all |
| `C27` PDC status | `377` | `A0`, normal operation |
| `C25` distances front, six fields | `365` | `1C2` bytes 4 to 7, in the middle four |
| `C26` distances rear, six fields | `36D` | `1C2` bytes 0 to 3, in the middle four |

The camera is a second service object, `CPxyCameraRearView` (block `E2`, instance
2). In reverse the plugin fills its status `E2.675` with "show the picture" and
asks for mode 5, PDC and camera, in `C22`. HmiMain then connects source 3 to the
front screen (`D7.060`) and starts the video (`D8.C01`). Reverse is taken from
`3B0` or `304`: a bus log of a car with an automatic gearbox has only the second.

The camera button sends a request, `C05` (`3AE` in later cars): one byte that says
activate or leave, one with the mode wanted. HmiMain drops it, because the module
it is meant for is not in an E60's network. The plugin gives this one property a
copy of its service object that counts as connected and hands the request to the
plugin. Brightness and contrast are `D8.302` and `D8.303`, the CIC's own.

For whoever wants to go on:

- Guide lines and distances only change the camera's settings (`E2.674`, `38F`),
  which an E60's gateway does not pass on.
- While the CIC starts, the camera's picture is the business of another program,
  EarlyVideo. What this plugin writes stays inside HmiMain, so there is no picture
  before the plugin runs.

## Build

Needs the QNX Momentics 6.3.2 SDK (gcc 3.3.5 for SH4), installed for a Linux
host, and Docker (on a Mac, Colima will do): the SDK's tools are 32-bit x86
Linux programs and run in a `linux/386` container.

```sh
QNX=~/Documents/QNX/qnx632 ./build.sh
stick/make-stick.sh /Volumes/STICK           # installs build/PRK
stick/make-stick.sh /Volumes/STICK remove    # removes it
```

The plugin folder's name must not have more than three letters: HmiMain passes
over longer ones.

GPL-3.0, see `LICENSE`. Not affiliated with BMW.
