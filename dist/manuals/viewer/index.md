# HD-Viewer manual for engineer

## Catagories

- [URL Routes](#URL-Routes)
- [Web service settings](#Web-service-settings)
- [Language packages](#Language-packages)
- [User settings](#User-settings)
- [QIDO Dataflow diagram](#QIDO-Dataflow-diagram)
- [FAQ](#FAQ)

---

## URL Routes <span id="URL-Routes"/>

### The viewer route structure:

<img src="assets/routeStructure.svg" alt="routeStructure"/>

### The queryParams:

- **All queryParams**

  - Can be mixed for multiple query conditions, connect different parameters with "&"
  - Accept multiple parameters, each parameter must be seperated by ","
  - Examples:
    - http://localhost/viewer/image?studydate=20220101-20220102&patientid=37270,25012
    - http://localhost/viewer/image?studydate=20220101-20220102&accessionno=20220101093642,20220101101522

- **studydate** accept formats:

  - Multiple _yyyyMMdd_,
    - Example: http://localhost/viewer/image?studydate=20220101,20220102
  - Study date range _yyyyMMdd-yyyyMMdd_
    - Example: http://localhost/viewer/image?studydate=20220101-20220102
  - Please **DO NOT** mix formats of studydate
    - **WRONG** example: http://localhost/viewer/image?studydate=20220101-20220102,20220103

- **screen**

  - Only accept number 0-4 (screen 1-5)
  - **DO NOT** open multi screen=0 tabs, this will cause infinity loop.
  - There are some issues about multi-screen feature now, open other screens first (screen=1,2...) then screen=0 is the only way working.
  - The screen layout will use user settings if it's provided.
  - Current multi-screen features:
    1. Series grid focusing sync
    2. Tool sync
  - Example:
    - screen 0: http://localhost/viewer/image?patientid=37270&screen=0
    - screen 1: http://localhost/viewer/image?screen=1 (open this tab first)

- **about** <a href="https://www.unicode.org/reports/tr35/tr35-dates.html#Date_Field_Symbol_Table">datetime format</a>

---

## Language packages <span id="Language-packages"/>

- Language packages are at directory: _public/viewer/Language_
- Current supported languages: _en-US, zh-TW_

---

## User settings <span id="User-settings"/>

- **UseSettings Samples**

  - Default all settings:
    - _<a href="assets/default-userSettings.json" download>default-userSettings.json</a>_
  - Minimal zh-TW settings:
    - _<a href="assets/minimal-userSettings-zh-TW.json" download>minimal-userSettings-zh-TW.json</a>_
  - Mammo hanging setting:
    - _<a href="assets/userSettings-zh-TW_MammoHang.json" download> userSettings-zh-TW_MammoHang.json</a>_

### Notes about tools/layout:

- Tools will be displayed based on **device type** and **modalitiesInStudy(0008,0061)**
  - Viewer will try to use the tools of "toolbar" settings first, then uses default (all available tools) if viewer can't find corresponding setting.
  - Focusing different series grid with different series modality will change tools in toolbar.
- "toolbar" align options:
  - start
  - center
  - end
- "toolbar" and "navigator(traditional)" anchor options:
  - top
  - left
  - bottom
  - right
- The anchor of "navigator(drawer)" can only be "right" or "left"
- Available tools:
  - NAVIGATOR
  - SERIES_GRID
  - IMAGE_GRID
  - CHANGE_SERIES
  - CHANGE_IMAGE
  - Wwwc
  - WwwcRegion
  - INVERT
  - (WL quick tool, for example:)
    ```
    {
      "text": "Soft Tissue",
      "icon": "Contrast",
      "WL": { "windowWidth": 350, "windowCenter": 50 }
    }
    ```
  - WL_SET_INPUT_VALUES
  - WL_SYNC_BY_RATIO_ENABLED
  - VOI_LUT
  - Zoom
  - ZOOM_REGION
  - Magnify
  - ZOOM_ORIGINAL
  - CLEAR_ZOOM
  - ROTATE_LEFT_90
  - ROTATE_RIGHT_90
  - MIRROR_HORIZONTAL
  - MIRROR_VERTICAL
  - CLEAR_ROTATE
  - Rotate (free rotate, default hidden)
  - Pan
  - Angle
  - Length
  - ArrowAnnotate
  - Bidirectional
  - CobbAngle
  - Probe
  - EllipticalRoi
  - RectangleRoi
  - FREEHAND_LENGTH
  - FreehandRoi
  - VHS
  - VLAS
  - Eraser
  - CLEAR_IMAGE_ANNOTATIONS
  - SYNC_ENABLED
  - OVERLAY_ENABLED
  - GRAPHIC_OVERLAY_ENABLED
  - REF_LINE_ENABLED
  - AUTO_LINK_ENABLED
  - RESET_SERIES
  - TAG_INFO
  - FULL_SCREEN
  - (tool grouping, for example:)
    ```
    {
      "text": "Zoom",
      "icon": "AspectRatio",
      "tools": ["Zoom", "ZOOM_REGION", "Magnify"]
    }
    ```
- <a href="https://mui.com/material-ui/material-icons">Available tool grouping icon source</a>
- Available overlays:
  - tags, for example: { "x00080060": "Modality" }
  - WINDOW/LEVEL
  - ZOOM
  - IMAGE_COUNT
  - PIXEL_SIZE
  - VIDEO_TIME
  - CURRENT_FRAME
  - FPS
- Layout grids and hanging protocol will be setted based on **study modalities**.
- Hanging protocol is **not** available on CD-viewer.
- Layout on mobile is limited by 1x2 or 2x1 series grids.
- Layout on tables is limited by 2x2 series/image grids.
- Layout on desktop is limited by 3x3 series/image grids.
- Mobile layout **cannot** use "IMAGE_GRID" tool (viewer will remove it automatically)
- First time loading image page layout decision workflow:
  1. Try to use hanging protocol if setting exists and QIDO result meet the hanging conditions (both conditions of study and series).
  2. If hanging failed/not exists, use the layout of current device/studyModalities if setting exists.
  3. If non of above condition was met, display all series of first study (limited by screen series layout)

---

## QIDO Dataflow diagram <span id="QIDO-Dataflow-diagram"/>

<img src="assets/dataflow.svg" alt="dataflow"/>

---

## FAQ <span id="FAQ">

### 1. Issue and workaround for Safari on iPhone

- **Issue description**

  1. Open viewer with safari on iPhone (initial direction: portrait) <br/>
     <img src="assets/normal-portrait.png" alt="normal-portrait" width="300px"/>
  2. Flip mobile to landscape, an "white area" appear on bottom. **(This is the issue)** <br/>
     <img src="assets/issue-landscape.png" alt="issue-landscape" width="600px"/>
  3. Tap on top of the screen, the "URL bar" appeared and everything looks fine now. <br/>
     <img src="assets/normal-landscape.png" alt="normal-landscape" width="600px"/>
  4. However this "white area" will appear again if you keep rotating the phone.

- **Issue explanation**

  This is not a bug, the height of "URL bar" was not included in browser's height of Safari. The SPA (single page application, not scrollable App) cannot avoid this issue.

- **Workaround of this issue**

  1. In web viewer website, click the up arrow-box icon. <br/>
     <img src="assets/addToHomeScreen-1.png" alt="addToHomeScreen-1" width="300px"/>
  2. Select Add to Home Screen. <br/>
     <img src="assets/addToHomeScreen-2.png" alt="addToHomeScreen-2" width="300px"/>
  3. Input the name you want to be displayed then click "Add". <br/>
     <img src="assets/addToHomeScreen-3.png" alt="addToHomeScreen-3" width="300px"/>
  4. The web viewer will became an App icon on your iPhone, the "white area" issue will be gone and viewer will feels like an native App.
  5. **The caveat** is user cannot refresh webpage anymore, close then reopen will be the only solution if any error occured.

---

<p style="text-align: center;">Thanks for reading</p>
<p style="text-align: center;">Sean Jiang 2023-10-05</p>
