+++
title = '🏕️ Camping: <Place> (<Month> 20XX)'
date = '{{ now.Format "2006-01-02" }}'
categories = ['Blog (Camping)']
tags = ['Camping', 'Photo', '<Prefecture>', '<Kind-of-Camp-Site>', '<Kind-of-Place>']

isCJKLanguage = false
description = '🏕️ A blog post about my photos I took at XXXX I stayed in Month 202X.'
summary = '📍 <Place>'

draft = true

# Params
googlePhotoUrl = ''
googleDriveUrl = ''
+++


## Story

In \<Month\> \<Year\>, ...

> The main story includes maps, photos, and links.

{{< carousel
  images="{IMG_XXXX.jpg,IMG_XXXX.jpg}"
  captions="{IMG_XXXX.jpg:Caption of XXXX,IMG_XXXX.jpg:Caption of XXXX}"
  >}}

{{< google-maps-2 "#" >}}

{{< figure
    src="IMG_XXXX.jpg"
    alt="IMG_XXXX.jpg"
    caption="Photo Caption"
    class="w50"
    >}}


## Gallery

{{< creative-commons lang="en" license="by-nc-sa" >}}

{{< google-photos-album lang="en" >}}


### iPhone 12 mini

{{< gallery >}}
  <img src="IMG_XXXX.jpg" alt="IMG_XXXX.jpg" class="grid-w50" />
  <img src="IMG_XXXX.jpg" alt="IMG_XXXX.jpg" class="grid-w50" />
{{< /gallery >}}


### α6500

{{< gallery >}}
  <img src="DSC0XXXX-Enhanced-NR.jpg" alt="DSC0XXXX-Enhanced-NR.jpg" class="grid-w60" />
  <img src="DSC0XXXX-Enhanced-NR.jpg" alt="DSC0XXXX-Enhanced-NR.jpg" class="grid-w40" />
{{< /gallery >}}

{{< google-drive-photo-raw lang="en" >}}


## Map

### <Camp-Site>

{{< google-maps-2
  url="#"
  >}}


## Change History

- 202X/XX/XX: First version.
