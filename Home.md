# Ace Combat Assault Horizon & NU Library Game Engine Wiki

## Table of Contents
1. [Overview](#overview)
2. [File Extraction](#file-extraction)
   - [QDF Archives](#qdf-archives)
   - [File Locations](#file-locations)
   - [Texture Information](#texture-information)
   - [File Samples](#file-samples)
3. [NU Library Game Engine](#nu-library-game-engine)
   - [Overview](#overview-1)
   - [Supported Games](#supported-games)
   - [Related GitHub Projects](#related-github-projects)
4. [Format Specification](#format-specification)
   - [NDXR Entry Information Command Table 1 (24 bytes)](#ndxr-entry-information-command-table-1-24-bytes)
   - [NDXR Entry Information Command Table 2 (Variable size)](#ndxr-entry-information-command-table-2-variable-size)
   - [NDXR Entry Information Command](#ndxr-entry-information-command)
   - [NDXR Entry Information (48 bytes)](#ndxr-entry-information-48-bytes)
   - [FHM Table Entry](#fhm-table-entry)
   - [FHM Table Address Entry](#fhm-table-address-entry)
5. [Extraction Tools](#extraction-tools)
   - [ZXstudio's QDF Tool](#zxstudios-qdf-tool)
   - [Cheat Engine (CE)](#cheat-engine-ce)
6. [Python Script Details](#python-script-details)
   - [Script Overview](#script-overview)
   - [Classes and Structures](#classes-and-structures)
   - [Functionality](#functionality)
7. [Contributions and Future Work](#contributions-and-future-work)
8. [Acknowledgments](#acknowledgments)

---

## Overview

This Wiki provides comprehensive information about **Ace Combat Assault Horizon (ACAH)**, its file formats, extraction tools, the **NU Library** game engine used by Namco, and related projects. The content is compiled from discussions and contributions on the ZenHAX forum.

---

## File Extraction

### QDF Archives

To extract 3D models and textures from **Ace Combat Assault Horizon**, the game's **QDF** archives need to be unpacked. This can be achieved using **ZXstudio's QDF tool**.

- **Tool**: [ZXstudio's QDF Tool](http://zxstudio.org/blog/open-horizon-downloads/)

### File Locations

Once the QDF archives are unpacked, the following file paths contain specific game assets:

| **Asset Type**               | **File Path**                                     |
|------------------------------|---------------------------------------------------|
| **Hero Aircraft Meshes**     | `/target/model_id/mech/plyr`                      |
| **NPC Aircraft Meshes**      | `/target/model_id/mech/airp/o_*`                  |
| **Destroyed Aircraft Meshes**| `/target/model_id/mech/airp/d_*`                  |
| **Textures for Meshes**      | `/target/model_id/tdb/plyr` and `/target/model_id/tdb/airp` |

### Texture Information

- **Texture Format**: The `.img` texture files contain **DDS DXT4** headers.
- **Compatibility Issue**: Simply renaming the `.img` extension to `.dds` does not resolve compatibility issues. Further processing is required to correctly utilize these textures.

### File Samples

To assist with research and testing, sample files for the **Tornado GR4** are available:

- **Download Tornado GR4 Files**: [MediaFire Download](http://www.mediafire.com/file/ozovxovel...d.zip/file)
- **Download Tornado GR4 Files**: [GitHub Repository - Samples](https://github.com/coreynguyen/bpy_ace_combat_assault_horizon_ps3/blob/main/assets/samples.zip)

---

## NU Library Game Engine

### Overview

The **NU Library** is a proprietary game engine developed by Namco, utilized across several of their titles, particularly during the **7th generation console era**. The engine supports unique formats for models and textures, such as **NUT** (texture) and **NUD** (model).

### Supported Games

The NU Library engine has been used in a variety of Namco-developed games. Below is a list of some notable titles:

| **Game Title**                          | **Year** | **Platform**            | **Formats Used**                                 |
|-----------------------------------------|----------|-------------------------|--------------------------------------------------|
| **Yumeria**                             | 2003     | PS2                     | -                                                |
| **R:Racing Evolution**                  | Late 2003| PS2                     | NUD (NUDP), TM2 (TIM2)                            |
| **Tekken 5 / Tekken 5: Dark Resurrection (Arcade)** | 2004 / Late 2005 | PS2 | NUD (NUDP), TM2 (TIM2), NPS (NPSF)               |
| **Starfox Assault**                     | 2005     | GameCube                | NUD (NUDC), NUT (NUTC), IDSP                      |
| **Tekken 5: Dark Resurrection (PS3 Port)** | 2006  | PS3                     | NUD (NDP3), NUT (NTP3)                             |
| **Tekken 6**                            | 2007     | PS3 & Xbox360            | PS3 - NUD (NDP3), NUT (NTP3); Xbox360 - NUD (NDXR), NUT (NTP3), NUB |
| **Time Crisis 4 PS3 Port**              | 2007     | PS3                     | NUD (NDP3), NUT (NTP3)                             |
| **Razing Storm**                        | 2008     | PS3                     | NUD (NDP3), NUT (NTP3)                             |
| **Mobile Suit Gundam: Extreme VS**      | 2010     | PS3                     | NUD (NDP3), NUT (NTP3), VBN                        |
| **Tekken Tag Tournament 2**             | 2011     | PS3, Xbox360, Wii U      | PS3 - NUD (NDP3), NUT (NTP3); Xbox360 - NUD (NDXR), NUT (NTP3); Wii U - NUT (NUWU) |
| **Wangan Midnight Maximum Tune 4**       | Late 2011| Linux                   | NUD (NDLX), NUT (NTLX)                             |
| **Ridge Racer Vita**                    | Late 2011| Vita                    | NUD (NDVI), NUT (NTVI)                             |
| **Smash Wii U**                         | 2014     | Wii U                   | NUD (NDP3), NUD (NDWU), NUT (NTP3), NUT (NTWU), NUS3BANK, VBN |
| **Pokken Tournament**                   | 2015     | Windows, Wii U, Switch   | NUD (NDWD), NUT (NTWD), NUS3BANK                    |
| **Smash Ultimate**                      | 2016     | Switch                   | NUMDLB, NUMSHB, NUTEXB, nu3audio                   |

### Related GitHub Projects

To aid in research and asset extraction, the following GitHub projects are recommended:

- [Ace Combat Blender Addon (GreenTrafficLight)](https://github.com/GreenTrafficLight/Ace-Combat-Blender-Addon)
- [Macross 30 Blender Addon (GreenTrafficLight)](https://github.com/GreenTrafficLight/Macross-30-Blender-Addon)
- **Smash Forge** – A tool for model extraction and manipulation for games using the NU Library engine.

---

## Format Specification

This section outlines the C-style structures used to parse the NDXR and FHM file formats in **Ace Combat Assault Horizon**. Each structure is detailed with relative address positions, data types, byte sizes, variables, and descriptions.

### NDXR Entry Information Command Table 1 (24 bytes)

| **Offset** | **Data Type** | **Size (Bytes)** | **Variable** | **Description**          |
|------------|---------------|------------------|--------------|--------------------------|
| 0x00       | `byte`        | 1                | `unk061`     | Unknown field 1          |
| 0x01       | `short`       | 2                | `unk062`     | Unknown field 2          |
| 0x03       | `long`        | 4                | `unk063`     | Unknown field 3          |
| 0x07       | `byte`        | 1                | `unk064`     | Unknown field 4          |
| 0x08       | `short`       | 2                | `unk065`     | Unknown field 5          |
| 0x0A       | `long`        | 4                | `unk066`     | Unknown field 6          |
| 0x0E       | `byte`        | 1                | `unk067`     | Unknown field 7          |
| 0x0F       | `byte`        | 1                | `unk068`     | Unknown field 8          |
| 0x10       | `byte`        | 1                | `unk069`     | Unknown field 9          |
| 0x11       | `byte`        | 1                | `unk070`     | Unknown field 10         |
| 0x12       | `byte`        | 1                | `unk071`     | Unknown field 11         |
| 0x13       | `byte`        | 1                | `unk072`     | Unknown field 12         |
| 0x14       | `byte`        | 1                | `unk073`     | Unknown field 13         |
| 0x15       | `byte`        | 1                | `unk074`     | Unknown field 14         |
| 0x16       | `byte`        | 1                | `unk075`     | Unknown field 15         |
| 0x17       | `byte`        | 1                | `unk076`     | Unknown field 16         |

---

### NDXR Entry Information Command Table 2 (Variable size)

| **Offset** | **Data Type** | **Size (Bytes)** | **Variable** | **Description**                     |
|------------|---------------|------------------|--------------|-------------------------------------|
| 0x00       | `long`        | 4                | `unk081`     | Unknown field 1                     |
| 0x04       | `long`        | 4                | `name_addr`  | Address of the name string          |
| 0x08       | `long`        | 4                | `unk083`     | Unknown field 2                     |
| 0x0C       | `long`        | 4                | `unk084`     | Unknown field 3                     |
| 0x10       | `float`       | 4                | `unk085`     | Unknown float field 1               |
| 0x14       | `float`       | 4                | `unk086`     | Unknown float field 2               |
| 0x18       | `float`       | 4                | `unk087`     | Unknown float field 3               |
| 0x1C       | `float`       | 4                | `unk088`     | Unknown float field 4               |

**Note**: The `name` string is read from the address specified by `name_addr`.

---

### NDXR Entry Information Command

| **Offset** | **Data Type** | **Size (Bytes)** | **Variable**    | **Description**                  |
|------------|---------------|------------------|-----------------|----------------------------------|
| 0x00       | `byte`        | 1                | `unk041`        | Unknown field 1                  |
| 0x01       | `short`       | 2                | `unk042`        | Unknown field 2                  |
| 0x03       | `byte`        | 1                | `unk043`        | Unknown field 3                  |
| 0x04       | `short`       | 2                | `unk044`        | Unknown field 4                  |
| 0x06       | `long`        | 4                | `unk045`        | Unknown field 5                  |
| 0x0A       | `short`       | 2                | `table1_count`  | Number of entries in Table 1      |
| 0x0C       | `short`       | 2                | `unk046`        | Unknown field 6                  |
| 0x0E       | `long`        | 4                | `unk047`        | Unknown field 7                  |
| 0x12       | `long`        | 4                | `unk048`        | Unknown field 8                  |
| 0x16       | `byte`        | 1                | `unk049`        | Unknown field 9                  |
| 0x17       | `short`       | 2                | `unk050`        | Unknown field 10                 |

Following these fields, there is an array of `table1` entries based on the `table1_count`, and potentially `table2` entries if certain conditions are met.

---

### NDXR Entry Information (48 bytes)

| **Offset** | **Data Type** | **Size (Bytes)** | **Variable** | **Description**                     |
|------------|---------------|------------------|--------------|-------------------------------------|
| 0x00       | `long`        | 4                | `face_addr`  | Address of the face buffer          |
| 0x04       | `long`        | 4                | `vert_addr`  | Address of the vertex buffer        |
| 0x08       | `long`        | 4                | `unk033`     | Unknown field 1                     |
| 0x0C       | `short`       | 2                | `vert_count` | Number of vertices                  |
| 0x0E       | `byte`        | 1                | `unk036`     | Unknown format identifier (related to vertex stride) |
| 0x0F       | `byte`        | 1                | `unk037`     | Unknown format field                |
| 0x10       | `long`        | 4                | `cmd_addr`   | Address of the command data         |
| 0x14       | `long`        | 4                | `unk038`     | Unknown field 2                     |
| 0x18       | `long`        | 4                | `unk039`     | Unknown field 3                     |
| 0x1C       | `long`        | 4                | `unk040`     | Unknown field 4                     |
| 0x20       | `short`       | 2                | `face_count` | Number of faces                     |
| 0x22       | `short`       | 2                | `unk042`     | Unknown field 5                     |
| 0x24       | `long`        | 4                | `unk043`     | Unknown field 6                     |
| 0x28       | `long`        | 4                | `unk044`     | Unknown field 7                     |
| 0x2C       | `long`        | 4                | `unk045`     | Unknown field 8                     |

---

### FHM Table Entry

| **Offset** | **Data Type** | **Size (Bytes)** | **Variable** | **Description**          |
|------------|---------------|------------------|--------------|--------------------------|
| 0x00       | `short`       | 2                | `unk031`     | Unknown field 1          |
| 0x02       | `short`       | 2                | `unk032`     | Unknown field 2          |
| 0x04       | `long`        | 4                | `unk033`     | Unknown field 3          |
| 0x08       | `long`        | 4                | `addr`        | Address of the data       |
| 0x0C       | `long`        | 4                | `size`        | Size of the data          |

---

### FHM Table Address Entry

| **Offset** | **Data Type** | **Size (Bytes)** | **Variable** | **Description**          |
|------------|---------------|------------------|--------------|--------------------------|
| 0x00       | `long`        | 4                | `unk021`     | Unknown field 1          |
| 0x04       | `long`        | 4                | `addr`        | Address of the table entry|

---

## Extraction Tools

### ZXstudio's QDF Tool

**ZXstudio's QDF Tool** is essential for unpacking the QDF archives used in **Ace Combat Assault Horizon**. This tool allows users to access and extract the necessary game assets for further processing.

- **Download**: [ZXstudio's QDF Tool](http://zxstudio.org/blog/open-horizon-downloads/)

### Cheat Engine (CE)

**Cheat Engine (CE)** is a popular tool used for memory dumping, which can be utilized to extract assets directly from the running game. This is particularly useful for obtaining memory dumps required by the import script.

- **Download**: [Cheat Engine Official Site](https://www.cheatengine.org/)

---

## Python Script Details

### Script Overview

The Python script developed by **mariokart64n** is designed to parse and import 3D models from **Ace Combat Assault Horizon** into Blender. It handles various file formats, including `.fhm` and `.ndxr`, and processes memory dumps from the PS3 version of **Ace Combat Infinity**.

### Classes and Structures

The script utilizes several classes to define the structure of the NDXR and FHM file formats. Below are the primary classes and their purposes:

- **`ndxr_entry_info_cmd_table2`**: Handles command table entries with name strings.
- **`ndxr_entry_info_cmd_table1`**: Manages command table entries with unknown fields.
- **`ndxr_entry_info_cmd`**: Parses command information, including multiple table entries.
- **`ndxr_entry_info`**: Manages entry information, including vertex and face data.
- **`ndxr_entry`**: Represents a single entry within the NDXR file, including vertex and face counts.
- **`ndxr_file`**: Handles the entire NDXR file, parsing all entries.
- **`fhm_table_addr_entry`**: Manages address entries within the FHM file.
- **`fhm_table_entry`**: Represents individual table entries within the FHM file.
- **`fhm_file`**: Parses the entire FHM file, extracting all table entries.

### Functionality

The script performs the following key functions:

1. **File Identification**: Determines the file type based on the file ID.
2. **Parsing FHM Files**: Reads and interprets the FHM container format, extracting embedded NDXR/NDXR files.
3. **Parsing NDXR Files**: Processes NDXR files to extract vertex, face, and texture data.
4. **Mesh Import**: Converts the extracted data into Blender meshes, handling UV maps and materials.
5. **Error Handling**: Identifies and reports unsupported file types and structures.

---

## Contributions and Future Work

The development of the **Ace Combat Assault Horizon Blender Import Script** is an ongoing collaborative effort. Contributions from the community are essential for enhancing the script's functionality and expanding support for additional features.

### Current Focus Areas

- **Improving UV Map Handling**: Addressing issues related to missing or corrupted UV maps during import.
- **Bone and Armature Support**: Implementing support for skeletal meshes and animation data.
- **Script Optimization**: Enhancing the script's performance and compatibility with various file formats.
- **Documentation**: Providing comprehensive documentation and format specifications to aid in further development.

### How to Contribute

- **Issue Reporting**: If you encounter any bugs or have suggestions for improvements, please open an issue in the repository.
- **Pull Requests**: Feel free to fork the repository and submit pull requests with your enhancements or bug fixes.
- **Sharing File Samples**: Contributions of memory dumps and file samples are invaluable for testing and improving the script.

### Future Goals

- **Universal Import Tool**: Strive towards creating a fully-featured tool capable of importing all assets, including armatures and animations, directly into Blender.
- **Community Collaboration**: Foster a collaborative environment where researchers and developers can share insights and tools related to the NU Library engine and Ace Combat series.
- **Integration with Other Engines**: Explore the potential for supporting other games using the NU Library engine through shared format specifications and tools.

---

## Acknowledgments

- **Octave**: For the initial research into QDF file unpacking and sharing valuable extraction tools.
- **wood5568**: For insights into the NU Library engine, providing a comprehensive list of supported games, and contributing to related GitHub projects.
- **GreenTrafficLight**: For developing the [Ace Combat Blender Addon](https://github.com/GreenTrafficLight/Ace-Combat-Blender-Addon) and [Macross 30 Blender Addon](https://github.com/GreenTrafficLight/Macross-30-Blender-Addon), which serve as inspirations and resources.
- **enmacderm**: For contributions to understanding the NDP3/NDXR formats and memory dump analysis, aiding in the development of the import script.
- **ZenHAX Community**: For fostering a collaborative environment for game research and tool development.

---

This Wiki will be updated as new information and tools become available. If you have any questions or suggestions, feel free to open an issue or contribute to the repository.
