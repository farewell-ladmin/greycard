# A RAF opens at the camera's aspect (2026-12-31)

A Fujifilm body set to 1:1, 16:9, or 65:24 writes that ratio's JPEG
and a RAF of the whole sensor. We opened the RAF whole, so a frame
shot as a panorama came up 4:3 beside its own JPEG. A RAF now opens at
the ratio it was shot at, as an Olympus frame has since §681: an edit
with no crop shows, develops, thumbnails, and exports at the camera's
frame, and nothing is stored.

## The fact

A RAF's metadata (the block at the header's 0x5C) holds
RawImageAspectRatio (0x115), two 16-bit words, down then across: 3 and
4 on a 4:3 frame, 1 and 1, 24 and 65. Beside it are the picture's own
rectangle, RawImageCropTopLeft (0x110, top then left) and
RawImageCroppedSize (0x111, height then width), which is the crop
rawler develops. The names are ExifTool's.

No rectangle is written for the ratio. The camera's JPEG is the
largest of that ratio about the picture's middle. Measured on a
GFX 50R, whose picture is 8256 by 6192 at (12, 8):

| Shot at | 0x115 | Camera JPEG | Where it lies in the picture |
|---|---|---|---|
| 4:3 | 3, 4 | 8256 by 6192 | all of it |
| 1:1 | 1, 1 | 6192 by 6192 | 1032 in from the left, centered |
| 65:24 | 24, 65 | 8256 by 3048 | 1572 down, centered |

The place was found by sliding each JPEG over the RAF's embedded
preview, which is the whole picture (4000 by 3000) whatever the
ratio. A frame held on end has the same words and a JPEG of the same
size with its orientation tag set: the ratio is the sensor's, not the
picture's as shown.

The 35mm format mode of a GFX is not this. It cuts the raw itself
(6768 by 4512) and writes 2 and 3, the cut's own ratio, so it reads as
no frame.

## The change

`style::frame_stream` reads a RAF by its magic: the three tags in one
walk of the metadata (`focus::fujifilm::raf_pairs`, which
`raf_cropped_size` now calls too), the frame as the largest rectangle
of the ratio about the middle of the picture, its cut side floored to
an even number, and the orientation from the embedded JPEG's EXIF. It
fills the same `CameraFrame` as Olympus, so geometry, the key, the
index's column, the thumbnails, the stand-in, and export follow with
no change to any of them. `.raf` joins the extensions whose head is
read for a frame.

No frame where the metadata lacks the rectangle or the ratio (an older
body's), where the ratio is the picture's own, and, as for every
maker, where the decoder develops another size than the rectangle.

The index's reader `maker-note fujifilm` is raised once, so each RAF
row's head is read again at the next pass over its folder and a row
whose frame is new has its key rewritten. Nothing is hashed or
decoded for it.

## What changes for existing edits

On a RAF shot at a ratio other than the sensor's: an edit with no
crop shows, exports, and thumbnails at the camera's frame where it
showed the whole sensor, and its kept pictures are made again once.
The whole sensor is the 4:3 ratio or Free away, as §681 has it. An
edit with a stored crop, a RAF shot at the sensor's ratio, and every
other maker's file are as they were.

## Tested

- `a_raf_shot_at_a_ratio_reads_as_that_part_of_the_picture` and
  `a_raf_without_its_rectangle_or_cut_to_its_ratio_has_no_frame`, on
  RAFs built in the test with no image data: 1:1 and 65:24 on the
  GFX 50R's numbers, a frame held on end, the read after the style
  reader's on one stream, and none for 4:3, a missing tag, a ratio of
  nothing, a crop mode cut to its own ratio, and an odd side at its
  own ratio.
- Real files, on copies: five GFX 50R RAFs exported through
  `greycard export` at a 2000 px long edge. 1:1 comes out 2000 by
  2000, 65:24 at 2000 by 738, each also held on end (738 by 2000),
  and 4:3 at 2000 by 1500 as before. Each framed export lies on its
  camera JPEG with no shift (searched 12 px each way).

## Open

- Only the GFX 50R was measured. Other bodies write the same tag, but
  their files were not read here, an X-Trans body's among them.
- The cut side is floored to an even number, which gives the 50R's
  3048 at 65:24. A body may round a ratio another way (to a multiple
  of 8 or 16, say), and the frame would then differ from its JPEG by
  a few rows. 16:9, 3:2, 5:4, and 7:6 were not measured.
- Camera match develops with no camera frame, as before.
