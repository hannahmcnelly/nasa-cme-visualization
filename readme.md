# NASA CMEs
Hannah McNelly

# NASA Website Scraping Using an API Key: Uncovering the fascinating secrets of CMEs in space

## What are CME instances and how do the two instances in 2016 compare to one another?

A Coronal Mass Ejection (CME) is a large burst of plasma and magnetic
field that erupts from the Sun’s surface and travels through space. CME
analysis involves studying these eruptions to predict when and how
strongly they might impact Earth, as powerful ones can disrupt
satellites, power grids, and communications.

Solar physicists study CMEs in order to protect our planet from
combining with our satellites, power grids and other communication
systems. Some interesting facts about them is that they can take
anywhere from 15 hours to days to travel to earth. They also can travel
to earth with speeds up to a shocking 5 million mph.

They may travel at insane speeds but when they arrive to earth they are
displayed around the sun as a pretty halo. The data I scraped from NASA
is specifically 2 CMEs that took place in September 2016, and were both
fast and wide enough to be significant enough to record.

### Scraping using an API key, looking into data and dropping columns

``` python
import pandas as pd
import time
import requests

Coronal = "https://api.nasa.gov/DONKI/CMEAnalysis?startDate=2016-09-01&endDate=2016-09-30&mostAccurateOnly=true&speed=500&halfAngle=30&catalog=ALL&api_key=jj2d0Yyijab32scO9bjJFZS2scygrJPiuqJSoC4T"

Coronal_r = requests.get(Coronal)
Coronal_data = Coronal_r.json()

Coronal_df = pd.DataFrame(Coronal_data)

time.sleep(3)

Coronal_df
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | time21_5 | latitude | longitude | halfAngle | speed | type | isMostAccurate | associatedCMEID | associatedCMEstartTime | note | ... | featureCode | dataLevel | measurementTechnique | imageType | tilt | minorHalfWidth | speedMeasuredAtHeight | submissionTime | versionId | link |
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
| 0 | 2016-09-06T14:18Z | -20.0 | 120.0 | 31.0 | 674.0 | C | True | 2016-09-06T08:54:00-CME-001 | 2016-09-06T08:54Z |  | ... | null | 1 | null | null | None | None | None | 2016-09-06T15:43Z | 1 | https://webtools.ccmc.gsfc.nasa.gov/DONKI/view... |
| 1 | 2016-09-15T04:24Z | -18.0 | -122.0 | 43.0 | 722.0 | C | True | 2016-09-14T23:36:00-CME-001 | 2016-09-14T23:36Z | Measured with swpc_cat using C3 and STA Cor2 i... | ... | null | 1 | null | null | None | None | None | 2016-09-15T13:22Z | 1 | https://webtools.ccmc.gsfc.nasa.gov/DONKI/view... |

<p>2 rows × 22 columns</p>
</div>

``` python
Coronal_df.dtypes
```

    time21_5                      str
    latitude                  float64
    longitude                 float64
    halfAngle                 float64
    speed                     float64
    type                          str
    isMostAccurate               bool
    associatedCMEID               str
    associatedCMEstartTime        str
    note                          str
    associatedCMELink             str
    catalog                       str
    featureCode                   str
    dataLevel                     str
    measurementTechnique          str
    imageType                     str
    tilt                       object
    minorHalfWidth             object
    speedMeasuredAtHeight      object
    submissionTime                str
    versionId                   int64
    link                          str
    dtype: object

``` python
Coronal_df.isnull().sum()
```

    time21_5                  0
    latitude                  0
    longitude                 0
    halfAngle                 0
    speed                     0
    type                      0
    isMostAccurate            0
    associatedCMEID           0
    associatedCMEstartTime    0
    note                      0
    associatedCMELink         0
    catalog                   0
    featureCode               0
    dataLevel                 0
    measurementTechnique      0
    imageType                 0
    tilt                      2
    minorHalfWidth            2
    speedMeasuredAtHeight     2
    submissionTime            0
    versionId                 0
    link                      0
    dtype: int64

Since there are 22 columns for both of these CMEs I decided to let go of
the ones that had null or None just to make future work cleaner.

``` python
cols_to_drop = ['isMostAccurate', 'dataLevel', 'imageType', 'tilt', 'minorHalfWidth', 'speedMeasuredAtHeight', 'featureCode', 'measurementTechnique', 'link', 'associatedCMELink', 'note', 'versionId']

Coronal_df = Coronal_df.drop(columns=cols_to_drop)
Coronal_df
```

<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }
&#10;    .dataframe tbody tr th {
        vertical-align: top;
    }
&#10;    .dataframe thead th {
        text-align: right;
    }
</style>

|  | time21_5 | latitude | longitude | halfAngle | speed | type | associatedCMEID | associatedCMEstartTime | catalog | submissionTime |
|----|----|----|----|----|----|----|----|----|----|----|
| 0 | 2016-09-06T14:18Z | -20.0 | 120.0 | 31.0 | 674.0 | C | 2016-09-06T08:54:00-CME-001 | 2016-09-06T08:54Z | M2M_CATALOG | 2016-09-06T15:43Z |
| 1 | 2016-09-15T04:24Z | -18.0 | -122.0 | 43.0 | 722.0 | C | 2016-09-14T23:36:00-CME-001 | 2016-09-14T23:36Z | M2M_CATALOG | 2016-09-15T13:22Z |

</div>

### Is there a clear difference in speed between CMEs?

One CME occured on September 6th 2016 (674 km/s) and the other occured
on September 14th 2016 (722 km/s). We can see that both the CMEs had
speeds that were pretty close but the September 14th CME 2 did have a
larger speed. This raises additional questions for researchers, such as
whether CME speed is related to the conditions on the Sun at the time of
eruption. Because CMEs come from large bursts from the Suns outer
atmosphere.

``` python
import seaborn as sns
import matplotlib.pyplot as plt

plt.figure(figsize=(8,5))

speeds = Coronal_df['speed']

sns.barplot(x=['CME 1', 'CME 2'], y=speeds, palette =['yellow', 'orange'], hue = speeds)

plt.title('CME Speeds')
plt.xlabel('CME')
plt.ylabel('Speed (km/s)')
plt.show()
```

![](readme_files/figure-commonmark/cell-6-output-1.png)

### How does speed and half angle play a role within these CMEs?

CME 2 has a larger speed and half angle meaning that there is a higher
chance of it being geoeffective. In other words CME 2 has a higher
likelihood of actualy impacting Earth. While CME 1 has a much smaller
speed and half angle, meaning it’s more narrow and focused. So it could
miss Earth entirely even if it’s aimed roughly in Earths direction.

``` python
cme1 = Coronal_df[Coronal_df['speed'] == 674]
cme2 = Coronal_df[Coronal_df['speed'] == 722]

plt.figure(figsize=(8,5))
plt.scatter(cme1['halfAngle'], cme1['speed'], color='orange', label='CME 1')
plt.scatter(cme2['halfAngle'], cme2['speed'], color='red', label='CME 2')

plt.title('Speed vs Half Angle')
plt.xlabel('Half Angle (degrees)')
plt.ylabel('Speed (km/s)')
plt.legend()
plt.show()
```

![](readme_files/figure-commonmark/cell-7-output-1.png)

### What is the intensity of each CME?

To calculate intensity I decided to use speed and half angle together.
Because these two features are the ones that work together to produce
the most intense CMEs.

More specifically, I used loc to grab only the speed and half angle that
are combined earlier in the code as intensity. Since these CMEs are
pretty similar in intensity I decided to use annot=True to display the
number on top to differenciate them more easily.

Since both CMEs are displaying almost the exact same orange color it
means they both are near the middle of the intensity scale. They are not
super weak or the super strong CMEs, however, they are notable CMEs
still.

``` python
import matplotlib.pyplot as plt
import seaborn as sns

Coronal_df['intensity'] = Coronal_df['speed'] * Coronal_df['halfAngle']

sns.heatmap([[Coronal_df.loc[0, 'intensity']]], annot=True, cmap='hot')
plt.title("CME 1 Intensity")
plt.show()

sns.heatmap([[Coronal_df.loc[1, 'intensity']]], annot=True, cmap='hot')
plt.title("CME 2 Intensity")
plt.show()
```

![](readme_files/figure-commonmark/cell-8-output-1.png)

![](readme_files/figure-commonmark/cell-8-output-2.png)
