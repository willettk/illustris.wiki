Classifications of the initial GZ-Illustris images were finished in April 2016. 

Since Illustris was part of GZ4 (the fourth phase of Galaxy Zoo, hosted on Ouroboros and starting in 2012), the subjects and classifications are included as part of the cumulative daily MongoDB files for all of Galaxy Zoo. An individual Illustris subject looks like this:

```
> db.galaxy_zoo_subjects.findOne({'metadata.survey':'illustris'})
{
	"_id" : ObjectId("55a818227a72617753000000"),
	"activated_at" : ISODate("2015-09-03T20:30:29.152Z"),
	"classification_count" : 40,
	"coords" : [ ],
	"created_at" : ISODate("2015-08-24T19:31:49.308Z"),
	"group" : {
		"_id" : ObjectId("55db71251766276613000001"),
		"zooniverse_id" : "GGZ0000008",
		"name" : "illustris"
	},
	"group_id" : ObjectId("55db71251766276613000001"),
	"location" : {
		"standard" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/standard/subdir_000/synthetic_image_25_camera_0_bg_0_standard.png",
		"inverted" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/inverted/subdir_000/synthetic_image_25_camera_0_bg_0_inverted.png",
		"thumbnail" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/thumbnail/subdir_000/synthetic_image_25_camera_0_bg_0_thumbnail.png",
		"fits" : {
			"3" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/fits/subdir_000/synthetic_image_25_band_3_camera_0_bg_0.fits",
			"4" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/fits/subdir_000/synthetic_image_25_band_4_camera_0_bg_0.fits",
			"5" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/fits/subdir_000/synthetic_image_25_band_5_camera_0_bg_0.fits"
		}
	},
	"metadata" : {
		"simulation" : "Illustris-1",
		"survey" : "illustris",
		"snapshot" : 135,
		"subdir" : 0,
		"subhalo_id" : 25,
		"camera" : 0,
		"background" : 0,
		"bands" : "grz",
		"mass_log_msun" : 11.54060473274719,
		"radius_half" : 9.2236,
		"sfr" : 0,
		"mag" : {
			"absmag_b" : "-20.5423",
			"absmag_g" : "-21.0227",
			"absmag_i" : "-22.2217",
			"absmag_k" : "-24.6015",
			"absmag_r" : "-21.8334",
			"absmag_u" : "-20.0077",
			"absmag_v" : "-21.4726",
			"absmag_z" : "-22.5105"
		},
		"priority" : "fixed_view",
		"provided_image_id" : "synthetic_image_25_camera_0_bg_0"
	},
	"project_id" : ObjectId("502a90cd516bcb060c000001"),
	"random" : 0.7670756063486447,
	"state" : "complete",
	"updated_at" : ISODate("2015-08-24T19:31:49.311Z"),
	"workflow_ids" : [
		ObjectId("55db71251766276613000002")
	],
	"zooniverse_id" : "AGZ0008863"
}
```

and an individual classification looks like this:

```
> db.galaxy_zoo_classifications.findOne({'workflow_id':ObjectId("55db71251766276613000002"),'user_name':'KWillett'})
{
	"_id" : ObjectId("55e8b23417662700c60004bb"),
	"subject_ids" : [
		ObjectId("55a818227a726177530001a6")
	],
	"annotations" : [
		{
			"lang" : "en"
		},
		{
			"illustris-0" : "a-0"
		},
		{
			"illustris-6" : "a-2"
		},
		{
			"illustris-10" : "a-1"
		},
		{
			"illustris-11" : "a-1"
		}
	],
	"project_id" : ObjectId("502a90cd516bcb060c000001"),
	"workflow_id" : ObjectId("55db71251766276613000002"),
	"updated_at" : ISODate("2015-09-03T20:48:52.803Z"),
	"created_at" : ISODate("2015-09-03T20:48:52Z"),
	"user_id" : ObjectId("503fad32ba40af241100063a"),
	"tutorial" : false,
	"subjects" : [
		{
			"id" : ObjectId("55a818227a726177530001a6"),
			"zooniverse_id" : "AGZ00088ht",
			"location" : {
				"standard" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/standard/subdir_005/synthetic_image_138422_camera_0_bg_0_standard.png",
				"inverted" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/inverted/subdir_005/synthetic_image_138422_camera_0_bg_0_inverted.png",
				"thumbnail" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/thumbnail/subdir_005/synthetic_image_138422_camera_0_bg_0_thumbnail.png",
				"fits" : {
					"3" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/fits/subdir_005/synthetic_image_138422_band_3_camera_0_bg_0.fits",
					"4" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/fits/subdir_005/synthetic_image_138422_band_4_camera_0_bg_0.fits",
					"5" : "http://www.galaxyzoo.org.s3.amazonaws.com/subjects/illustris/fits/subdir_005/synthetic_image_138422_band_5_camera_0_bg_0.fits"
				}
			},
			"coords" : [ ],
			"metadata" : {
				"counters" : {

				}
			}
		}
	],
	"user_name" : "KWillett"
}
```

Ouroboros also makes CSV files with the classifications **split by dataset**, which can be very useful. Those are generated weekly and are located on the AWS bucket `s3://zooniverse-data/ouroboros/`. If you have the AWS command-line client installed, and you have access to the bucket, you can download the file like this:

```aws s3 cp s3://zooniverse-data/ouroboros/2016-05-15_galaxy_zoo_illustris_classifications.csv.tar.gz .```

Note that why one usually replaces the YYYY-MM-DD string in the filename above to get the most recent data available, it shouldn't make any difference for Illustris since all the classifications are finished. The total size of that file is about 100 MB, so we may want to store it somewhere besides this Github repo.

The Illustris data (like all phases of Galaxy Zoo) have been fully assembled by Kyle Willett on the UMN extragal server, although that's imminently to be put somewhere more public-facing (at least for the GZ science team). Data on `/data/extragal/willett/gz4/illustris` includes:

- `catalogs/` - CSV/FITS tables of the collated classifications, run with the [aggregation code](https://github.com/CitizenScienceInAstronomyWorkshop/gz_reduction_sandbox) written by Brooke and Kyle.
- `fits/` - raw FITS images of every cutout for the GZ-Illustris sample. There are 48 FITS images for each unique galaxy: (3 bands, corresponding to g, r, and i) x (4 camera angles) x (4 backgrounds).
- `metadata/` - the same information stored in the `subjects` on MongoDB. A very small subset of the full data available for each subject via Illustris; this only includes the subhalo_id, camera angle, background, absolute magnitudes, half-light radius, stellar mass, and star formation rate.
- `png/` - the actual color-composite images used on the GZ site (we used PNGs instead of JPGs). 16 images for each unique galaxy: (4 camera angles) x (4 backgrounds).