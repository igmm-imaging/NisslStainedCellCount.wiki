**Use-Case:** This ImageJ(Fiji) macro was written to quantify the number of cells within a defined region-of-interest on Nissl stained histopathological images.

**Input:** The macro expects a three-channel (R,G,B) colour image.  

**Macro structure:** First, the Red and Blue channels are closed and the Green channel is selected.

`selectImage(ch[0]);`
`close()`

`selectImage(ch[2]);`
`close()`

`selectImage(ch[1]);`

The user is then asked to identify the appropriate thresholding which selects most of the cell information they're interested in

`setOption("BlackBackground", false);`
`run("Threshold...");`
`waitForUser("After thresholding click on OK!");`

Next, the user would need to place the ROI on the desired region and press on OK

`run("Specify...", "width=1879 height=1271 x=3033 y=929 slice=1");`

`waitForUser("Place oval ROI on desired region, then press OK");`

Finally, the 'Analyze Particles' functionality is used to detect objects with certain dimensions. In this case, 50-3000 (in pixel units).

`run("Analyze Particles...", "size=50-3000 pixel show=Outlines display exclude summarize add");`


**Output:** A count of the number of cells is displayed in the summary window.