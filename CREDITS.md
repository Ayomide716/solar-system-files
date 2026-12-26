# Credits and licences

Licences read at their source on 24 December 2026.

## Terms
- NASA images and media: generally not under copyright in the US, texture maps for 3D models named explicitly; NASA must be credited and no endorsement implied. (nasa.gov, images and media guidelines)
- JPL images: any purpose without prior permission; credit "Courtesy NASA/JPL-Caltech". (jpl.nasa.gov, image use policy)
- STScI (Hubble): may be freely used as in the public domain; credit NASA and STScI. (stsci.edu/copyright)
- SDO: not copyrighted; credit "Courtesy of NASA/SDO and the AIA, EVE, and HMI science teams". The page speaks of non-commercial and educational use, so ask before selling this. (sdo.gsfc.nasa.gov, data rules)
- USGS data: US public domain. (usgs.gov, data licensing)
- USGS Astrogeology map pages: "Use Constraints: None" or "Please cite authors". 13 map pages were read one by one (Europa, both Mars maps, both Mercury maps, the Moon height merge, Phobos, Rhea, Titan, both Venus maps, Vesta, Iapetus). The rest come from the same collection but their pages were not opened singly: Moon WAC and LOLA, Mars MDIM 2.1, Io, Ganymede, Callisto, Enceladus, Tethys, Dione, Triton, Pluto, Charon, Ceres, Apollo 17 and Gale site maps.
- NOAA satellites: open to the public, use as desired; attribution asked; altered data must not be called original. The clouds here are altered (gaps filled, cleaned). (registry.opendata.aws/noaa-jpss)
- ESA WorldCover Sentinel-2 composite: CC BY 4.0. "© ESA WorldCover project / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium". Colours were adjusted here.
- Terrain Tiles on AWS: "3DEP data courtesy of the U.S. Geological Survey".

## Maps
- Sun: SDO HMI and AIA browse images, 26 November to 23 December 2026.
- Mercury: MESSENGER MDIS basemap and colour, USGS height map 665 m.
- Venus: Magellan radar mosaic 75 m and topography 4.6 km (landing only).
- Earth: Blue Marble Next Generation (December), Black Marble 2016, GEBCO relief as published by NASA, NOAA-20 VIIRS clouds of 22 December 2026.
- Moon: CGI Moon Kit (NASA/GSFC SVS), LRO LOLA 118 m, LRO WAC 100 m, LOLA and SELENE Kaguya merge 59 m, LROC Apollo 17 heights and orthophoto (NASA/GSFC/Arizona State University/USGS).
- Mars: Viking MDIM 2.1 colour, MOLA 463 m; Gale crater HiRISE and CTX products made by USGS for MSL (NASA/JPL-Caltech/University of Arizona/USGS).
- Phobos: Viking, DLR control. Ceres and Vesta: Dawn FC (NASA/JPL-Caltech/UCLA/MPS/DLR/IDA).
- Jupiter, Saturn, Uranus, Neptune: OPAL global maps. "This work used data acquired from the NASA/ESA HST Space Telescope, associated with OPAL program (PI: Simon, GO13937), and archived by the Space Telescope Science Institute, which is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS 5-26555. All maps are available at http://dx.doi.org/10.17909/T9G593."
- Jupiter hues and poles: PIA07782. Saturn's rings: PIA06175 (NASA/JPL/Space Science Institute).
- Io, Europa, Ganymede, Callisto: Voyager and Galileo SSI mosaics (NASA/JPL/USGS).
- Enceladus, Tethys, Dione, Rhea, Iapetus: Cassini and Voyager mosaics (NASA/JPL/SSI/USGS). Triton: Voyager 2 (NASA/JPL/USGS).
- Pluto and Charon: New Horizons (NASA/JHUAPL/SwRI/USGS).
- Milky Way: Deep Star Maps 2020, NASA/Goddard Space Flight Center Scientific Visualization Studio, Gaia DR2: ESA/Gaia/DPAC.
- Stars: Hipparcos positions through d3-celestial (Olaf Frohn, BSD 3-clause).
- Typeface: Host Grotesk (SIL Open Font License 1.1).

## Generated, not photographed
Venus's and Titan's cloud tops, all volumetric clouds in the dives, Jupiter's lower decks and lightning, stones, shrubs, smallest craters, sand ripples, Venus's ground finer than the radar maps (lava flows, domes, pits, rifts and cliffs), the close-up craters, cracks and rock on every world and the close-up swirls on the gas worlds (anything finer than the maps above), the billows on Earth's clouds, the motion of all gas, the Sun's boiling and corona, unmapped parts of Pluto, Charon, Triton and small gaps elsewhere.

## Sound (added 24 December 2026)

- Background music: "Ambient 1" and "Ambient 3" by Nikola Whallon, from the space game Naev, licensed CC BY 3.0 (https://creativecommons.org/licenses/by/3.0/). Licence read in Naev's own sound licence list and in the copyright file of Ubuntu's official naev-data package, which is where the files came from. Changed: slowed to 82%, softened, given an echo and joined into one loop.
- Wind and thunder: made from "Perseverance Rover's SuperCam Records Wind on Mars", recorded 22 February 2021. Credit: NASA/JPL-Caltech/LANL/CNES/CNRS/ISAE-Supaero. The recording is too deep for a phone speaker, so it was raised in pitch and stretched. The hiss in the wind and the cracks in the thunder are generated. On Earth, Venus and Jupiter this is a stand-in, not a recording of those worlds.
- The Sun's boiling, loops and glow are generated on top of the SDO photos named above. The loops stand where SDO saw active regions; the eight big arches are placed by eye.

## Added in version 5.0 (24 December 2026), all generated
- Northern and southern lights: generated curtains in a ring round Earth's magnetic poles. They are not a forecast or a recording.
- Io's volcanoes: generated plumes and glowing lava. The places are real: they come from the published list of Io's named features (International Astronomical Union names), checked against the USGS map used here. Plume heights are approximate. Which ones are erupting today is not known, so all of them are shown.
- Saturn's rings up close: the chunks of ice are generated and drawn far bigger than the real ones (mostly pebbles to houses). How many there are, and where the gaps are, follows the Cassini colour scan PIA06175.

## Added in version 6.0 (24 December 2026)

- **Night sky:** NASA Deep Star Maps 2020 (NASA Goddard Scientific Visualization Studio, public domain), cleaned of grain and recoloured with `tools/milky.py`. The finest folds of cloud and the faint star dust are generated in the shader.
- **Sky events:** dates, times and paths checked against
  - Eclipse predictions by Fred Espenak: eclipsewise.com path tables for 6 February 2027, 2 August 2027 and 22 July 2028, and the page for the lunar eclipse of 31 December 2028; NASA Goddard's list of eclipses during 2027
  - Lagos on 6 February 2027: orbitalradar.com and space.com
  - Three shadows on Jupiter, 20 March 2032: universetoday.com for the date, and the E5 theory in the astronomy-engine library (MIT licence) for which moons and when
  - Saturn's rings edge on, 15 October 2038: The Planetary Society's table of ring plane crossings
- **Positions:** Moon terms from Jean Meeus, *Astronomical Algorithms*; corrections for Jupiter's four big moons were fitted to the E5 theory with astronomy-engine, which is not shipped in the app.
- **Generated, not photographed:** the pearl outer air of the Sun during the total eclipse, and the red of the Moon in Earth's shadow.

## Added in version 7.0 (24 December 2026)

- **Europa landing (Conamara Chaos):** Galileo pictures from the USGS Astrogeology controlled mosaics on the Registry of Open Data on AWS, 12ESCHAOS_01 (9 m), E6ESBRTPLN01 (53 m) and E6ESDRKLIN01 (179 m), licence CC0 1.0, doi 10.5066/P99HX1H3 and 10.5066/P9VKKK7C, over the USGS Voyager and Galileo global mosaic (500 m). NASA/JPL/USGS. No height map this fine exists, so the heights are worked out from light and shade in those pictures.
- **Pluto landing (Vega Terra):** New Horizons global mosaic, 300 m. NASA/Johns Hopkins University Applied Physics Laboratory/Southwest Research Institute/USGS. Craters stand where the picture shows them; their depths follow the usual shape for craters that size.
- **Titan landing (Kraken Mare):** Cassini radar (SAR HiSAR mosaic, about 350 m), NASA/JPL-Caltech/ASI/USGS. The coastline is from the radar.
- **Sky from the ground:** Jupiter over Europa and Charon over Pluto stand at their true size and place, from the same positions as the rest of the app. Titan's sky is generated thick haze, so Saturn doesn't show through it.
- **Generated, not photographed:** everything on these three grounds finer than the pictures above (stones, ripples, frost, small ridges, pits and hills), the dust at touchdown, and the finer ground you see when you zoom in close by hand on any world.

## Changed in version 7.1 (24 December 2026)

- No new sources. Pluto's thin haze seen from low down is generated, like the rest of its air. Low flying now goes about 8 km out, over the wider and coarser map around each landing place, where the finest ground is generated.

## Added in version 8.0 and Solar System Live 1.0 (24 December 2026)

- **Tranquility Base (Apollo 11's landing place):** photo from Kaguya's Terrain Camera, TC1S2B0_01_05168N005E0237, 10 m, JAXA/SELENE, orthorectified by USGS Astrogeology, licence CC0 1.0 (Registry of Open Data on AWS). Heights from the LOLA and Kaguya merge, 59 m (NASA/USGS/JAXA). The small craters' depths are worked out from light and shade in that one photo, so they are estimates. Stones and the smallest craters are generated.
- **Taurus-Littrow:** the heights round the landing place were drawn twice as tall as they really are in versions 3.0 to 7.1. The source stores them in half metres. Corrected here.
- **Apollo 11:** times from "Apollo by the Numbers" (NASA SP-4029, Richard Orloff). The paths between the known points are worked out from gravity (orbit.js), so they pass through the recorded places at the recorded times but are not NASA's own tracking data.
- **Voyager 1 and 2:** launch and closest approach times and distances from the NASA Space Science Data Coordinated Archive. The paths between them are worked out the same way; the turn each planet gives comes out within 1.3 degrees of what the next leg needs.
- **The spacecraft:** models built in code for this app from published sizes. Not taken from anyone's model. Small parts are simplified.
- **Saturn and Neptune dives:** the outer view is the Hubble OPAL map. Everything below the cloud tops is generated from what is known of the layers there; no camera has been that deep.
- **USGS map pages opened one by one on 24 December 2026 before sharing the maps:** Moon LOLA 118 m, Moon WAC 100 m, Mars Viking colour 232 m, Io colour merge, Ganymede 1 km, Callisto 1 km, Enceladus 110 m, Tethys 293 m, Dione 154 m, Triton colour 600 m, Pluto height map 300 m, Charon 300 m, Ceres 140 m. Every one says public domain or no access limits, with "None" or "Please cite authors" for use. Two pages would not open, the Pluto picture mosaic and Ganymede in colour; their sister maps from the same missions carry the same terms.

## Added in page version 3: past Pluto (26 December 2026)

- **Stars:** places, brightness and colours of 10,161 stars from the HYG database 4.1 by David Nash (github.com/astronexus/HYG-Database), licence CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Changed: cut down to the stars you can see without a telescope and those within 60 light years, and packed small. The file made from it, `beyond/stars.json`, is shared under the same licence. 203 of them have no measured distance there and stand at 3,000 light years.
- **The eight stars you can visit:** distances, sizes, temperatures and facts read on Wikipedia on 26 December 2026 (list of nearest stars, and the pages of Proxima Centauri, Alpha Centauri, Barnard's Star, Sirius, Epsilon Eridani, Tau Ceti, Vega and Betelgeuse). Betelgeuse's distance is uncertain: 400 to 600 light years, shown as 500. Tau Ceti's planets are disputed, so none are mentioned. The faint ones are drawn brighter than they are, or they could not be seen.
- **How the other stars look up close (page version 4):** no camera has seen one this near. They are drawn with our own Sun's surface, from the SDO images credited above, with its simulated boiling, loops and glow, turned to another side and recoloured to each star's heat. Their colours are made as strong as the Sun's is here. Betelgeuse has larger cells, as real giant stars do.
- **Voyager 1 at one light day:** reached in November 2026 (NASA, through EarthSky, Smithsonian and NASASpaceflight).
- **The Milky Way from outside:** drawn for this app. Nobody has a photo of it. The arms follow the measured positions in Reid et al. 2019, "Trigonometric Parallaxes of High-mass Star-forming Regions: Our View of the Milky Way" (ApJ 885, 131); the central bar is turned about 28 degrees from our line of sight. Clumps, dust threads and star clouds are generated. The far side of the galaxy is little measured, so the arms are carried on there by their own curve.
- **The black hole, Sagittarius A*:** 4.3 million Suns, about 27,000 light years away (GRAVITY collaboration, through Wikipedia). Light paths are worked out from Einstein's equations for a hole that does not spin, as seen by someone falling in, and tested against the known answers (size of the shadow, bending of light far out). Whether and how fast the real one spins is not settled. The ring of gas is drawn and made much brighter than the real one, which is thin and faint; its brighter side and its shape come from the equations. The sky behind it is drawn.

## Added in page version 5: Hawaii, Io, Enceladus, the living Earth (26 December 2026)

- **Hawaii landing (Kalalau Beach, Nā Pali coast, Kauai):** heights from Terrain Tiles on AWS, "3DEP data courtesy of the U.S. Geological Survey", about 10 m. Colours from the ESA WorldCover Sentinel-2 composite, licence CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/): "© ESA WorldCover project / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium". The shoreline comes from the near infrared band of the same composite. Changed: cut to the coast, colours adjusted, shadows softened, packed small. These pictures travel in the update file.
- **Hawaii, generated:** the sea and all its waves, foam and shallows, the depth of the water, clouds, stones, plants, and every ledge, gully and rock layer finer than 10 m.
- **Io landing (Dazhbog Patera) and Enceladus landing (Damascus Sulcus):** the wide views are the Voyager and Galileo mosaic of Io (NASA/JPL/USGS) and the Cassini mosaic of Enceladus, 110 m (NASA/JPL/Space Science Institute, mosaic USGS). Nobody has measured either ground up close. The lava lake and its flow, the crust, the fire fountains, the crack's depth, the ice blocks and the jets are generated. The jets stand on the cracks in that mosaic.
- **Jupiter over Io and Saturn over Enceladus** stand at their true size and place.
- **Living Earth:** the cloud map is the NOAA-20 one above, now drifting. The drift, the storm lightning and the way the city lights come on are generated; the lights themselves are NASA's Black Marble.
- **The day you were born:** worked out from the same planet positions as the rest of the app. Sizes and gaps in that view are not to scale.
- **Sea:** "Ocean waves" by Luftrum (https://freesound.org/people/Luftrum/sounds/48412/), licence CC BY.
- **Lava:** a fireplace by ezwa (https://soundbible.com/1543-Fireplace.html), public domain, and a storm by Digifish Music (https://freesound.org/people/digifishmusic/sounds/41739/), licence CC BY. It is a stand-in: nobody has recorded Io, and in its near vacuum you would hear nothing.
- **River:** "Stream" by gluckose (https://freesound.org/people/gluckose/sounds/333987/), CC0. **Earth's breeze:** wind by Felix Blume (https://freesound.org/people/felix.blume/sounds/217506/), CC0.
- These four came from the sound list of the open app Blanket, where the licences were read on 26 December 2026; the freesound pages themselves were not opened. Changed: cut into loops, filtered for a phone speaker, made quieter or louder.

## The map files offered for download
The same maps, cut into tiles, some with gaps filled and colours balanced as described above. Nothing in them comes from ESA WorldCover or the 3DEP terrain; those are used only in the two landings on Earth. The canyon stays inside the apps, and Hawaii travels in the update file.
