# COMP 3512 - Example API Requests
**Yusa Al-Azzawi <br> 201753416** <br>

**API URL:** https://assignment-3-comp-3512.onrender.com

Using Render's free hosting. 

## Paintings

| API Request URL | Description |
| --- | --- |
|https://assignment-3-comp-3512.onrender.com/api/paintings|Returns all painting data.|
|https://assignment-3-comp-3512.onrender.com/api/painting/433|Returns painting with an ID of 433.|
|https://assignment-3-comp-3512.onrender.com/api/painting/sdfds|Returns an error message because there are no paintings with an ID of "sdfds"|
|https://assignment-3-comp-3512.onrender.com/api/painting/43374534856|Returns an error message because there are no paintings with an ID of 43374534856.|
|https://assignment-3-comp-3512.onrender.com/api/painting/gallery/7|Returns all paintings with the galleryID of 7.|
|https://assignment-3-comp-3512.onrender.com/api/painting/gallery/43374534856|Returns an error message because no gallery with this ID exist.|
|https://assignment-3-comp-3512.onrender.com/api/painting/artist/106|Returns all paintings with the artistID of 106.|
|https://assignment-3-comp-3512.onrender.com/api/painting/artist/43374534856|Returns an error message because no paintings with this artistID exist.|
|https://assignment-3-comp-3512.onrender.com/api/painting/year/1850/1900|Returns all paintings between the minimum year of 1850 and maximum year of 1900.|
|https://assignment-3-comp-3512.onrender.com/api/painting/year/1900/1850|Returns an error message because minimum year is greater than maximum year.|
|https://assignment-3-comp-3512.onrender.com/api/painting/year/2200/2400|Returns an error message because no paintings have been made between the years of 2200 to 2400.|
|https://assignment-3-comp-3512.onrender.com/api/painting/title/self|Returns all paintings with a title that includes the word "self".|
|https://assignment-3-comp-3512.onrender.com/api/painting/title/dfjkghdfkgh|Returns an error message because no paintings include the text "dfjkghdfkgh".|

## Artists
| API Request URL | Description |
| --- | --- |
|https://assignment-3-comp-3512.onrender.com/api/artists|Returns all artist data|
|https://assignment-3-comp-3512.onrender.com/api/artists/Netherlands|Returns all artists with a nationality of Netherlands.|
|https://assignment-3-comp-3512.onrender.com/api/artists/sdfjjsdf|Returns an error message because no artists have a nationality of "sdfjjsdf".|

**IMPORTANT NOTE**: The next three test URLs do not work as intended, because the API routes for **/api/artists/year/min/max/country** **are formatted differently than the test links provided**, where country comes **before** minimum and maximum year.

**Format Provided:**
<figure>
  <img width="795" height="105" alt="image" src="https://github.com/user-attachments/assets/d05ddc5f-9c8e-47fd-a621-16f7cdb716ab" />
</figure>

### Provided Test URL: 
| API Request URL | Description |
| --- | --- |
|https://assignment-3-comp-3512.onrender.com/api/artists/year/France/1800/1900|Returns an error message, incorrect format.|
|https://assignment-3-comp-3512.onrender.com/api/artists/year/dsfdskj/1800/1900|Returns an error message, incorrect format.|
|https://assignment-3-comp-3512.onrender.com/api/artists/year/France/1900/1700|Returns an error message, incorrect format.|

These links will not work, because **country** comes before **min/max.**

<hr>

### Corrected Test URLs:
| API Request URl | Description |
| --- | --- |
|https://assignment-3-comp-3512.onrender.com/api/artists/year/1800/1900/France|Returns all artists from France born between the years of 1800-1900.|
|https://assignment-3-comp-3512.onrender.com/api/artists/year/1800/1900/dsfdskj|Returns an error message, because no artists born between the years of 1800-1900 are from "dsfdskj".|
|https://assignment-3-comp-3512.onrender.com/api/artists/year/1900/1700/France|Returns an error message, because minimum year is greater than maximum year.|

These will, because **country** comes after **min/max.**

## Galleries
| API Request URL | Description |
| --- | --- |
|https://assignment-3-comp-3512.onrender.com/api/galleries|Returns all gallery data.|
|https://assignment-3-comp-3512.onrender.com/api/galleries/france|Returns all gallerys that are from France.|
|https://assignment-3-comp-3512.onrender.com/api/galleries/kcvhvxchbkcj|Returns an error message, because no galleries are from "kcvhvxchbkcj"|
