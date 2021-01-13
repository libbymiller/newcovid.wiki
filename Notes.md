Out of interest, we're trying to get this code (from [here](https://github.com/nicholasdavies/newcovid)) working so we can try the simulations with different parameters. This really is just for interest, we're learning R at the same time.

The paper is available as a [preprint](https://cmmid.github.io/topics/covid19/reports/uk-novel-variant/2020_12_23_Transmissibility_and_severity_of_VOC_202012_01_in_England.pdf) and is currently under peer review.

# Notes

## 13 Jan 2020

Yesterday late I found [this](https://github.com/ScottishCovidResponse/covid-uk/wiki) - which looks like - and indeed seems to be - full documentation and a simple runner for the underlying covidm model that newcovid uses. This is _amazing_! I've run through it this evening and it works fine. It uses this [api](https://github.com/ScottishCovidResponse/data_pipeline_api) for the data which a bit opaque (though not as opaque as the newcovid repo).

Obvs it doesn't do the newcovid strain. But it's the closest by far to actually having something modifiable. There's even a docker file!

The docs say it's only running the simulations for Scotland, but the code seems to be for England and Wales too. So I'm runnning everything:

`./scripts/run_model.sh n r` (n is 1, 2.1, 2.2, 3, 4, 5, or 6). 

r the number of stochastic realisations to run should be 50, but I'm doing 5 for now

* 1 - 12 week interventions
* 2.1 - national triggering
* 2.2 - local triggering
* 3 - lockdowns
* 4 - elder care during school closures
* 5 - R0 analysis
* 6 - leisure and sports analyses

then `Rscript scripts/UK-view.R` to inspect the graphs.

## 12 Jan 2020

A few bits of progress
 * taking an early snapshot of the repo is less inconsistent, and so...
 * 16 cores on GCP to run fit.R didn't actually complete overnight but would have done eventually if I'd have set it up properly
 * the resulting file pp10.qs is actually included in later iterations of the repo do I didn't need to run it anyway (fit.R also generates some pdfs and pngs, some identifiable in the paper)
 * I did a bit of reading about [MCMC](https://en.wikipedia.org/wiki/Markov_chain_Monte_Carlo) and [some basic stuff on genetic algorithms](https://algotech.netlify.app/blog/optimization-with-genetic-algorithm/) so understand a little bit more what's going on
 * I still don't understand where the actual data comes from and where to change it
 * looking at the repo, I see refs to pp10.qs, pp17, pp18 - what are these? reruns based on dates?
 * I re-ran the examples. None of the V2 ones work (whyyy??) but the V1 examples are ok.

## 11 Jan 2020

I got fit.R running though I think maybe 50% of its run by using 1% of the loops. This takes 24 minutes on my laptop, with the main iteration taking about 14 minutes. On GCP c2-standard-8 (8 vCPUs, 32 GB memory), build was 1m45, and an iteration 6m50, so about twice as fast. And nowhere near fast enough, we'd be looking at days even with 8 cores. I've not been able to spin up a GPU today because of resource contention, but I wonder if that would help? I'm also not allowed to have more than 78 cores on GCP at the moment, so I can't just throw CPU at it.

I have a set of linux instructions to get it up and running at least which I've added to `covidm_for_fitting/README.md`.

`fit.R` writes files to `fits` so perhaps that suggest an ordering of what to run first.

I think I need to read the paper more closely to understand the names of the R files.


## 10 Jan 2020

To try and replicate sbp's problems installing, I've added a file to [uninstall all user libraries](blob/master/0-install-packages.R) - I can't replicate his issues though. I've added more library dependencies to [install all](blob/master/0-install-packages.R). 

sbp thinks fit.R looks interesting, I was getting

`Rscript fit.R` fails with `Error in cpp_chgI(TRUE) : could not find function "cpp_chgI"`

This turned out to be from a recent change in the original codebase, so

`git checkout 51c0b8a17a9a24e115d8b cpp_funcs.R `

works. It takes probably days? (I stopped it last time after a few hours) at 400% CPU on my computer. And I guess the fact that the code's being changed makes things difficult. So maybe need a better computer.

## 9 Jan 2020

Uploaded this fork, where the only edits are some minor [hints in the readme](https://github.com/libbymiller/newcovid/blob/master/covidm_for_fitting/README.md) about installation on a Mac, plus some edits to `covidm_for_fitting/examples/v1` to add things like the source of the R libraries which seem to be needed. V1 examples now work for me, and I can see roughly at a high level that it's loading data from `covidm_for_fitting/data/` and generating plots from that which is presumably a small subset of the full data?

This data doesn't seem to work with the V2 model which fails on checking that some data exists in `R/v2/cm2_params.R ` -  

```        reqp(i, "dE2",  "is.numeric(dE2) & all(dE2 >= 0) & any(dE2 > 0)");
        reqp(i, "dIp2", "is.numeric(dIp2) & all(dIp2 >= 0) & any(dIp2 > 0)");
        reqp(i, "dIs2", "is.numeric(dIs2) & all(dIs2 >= 0) & any(dIs2 > 0)");
        reqp(i, "dIa2", "is.numeric(dIa2) & all(dIa2 >= 0) & any(dIa2 > 0)");
```

so I'm guessing the issue is just that the sample data is incorrect for the 2nd model (you can see this by adding a line `print(parameters[i]);` around line 65 of `R/v2/cm2_params.R`) This model (v2) is faster according to the readme, and all the other R scripts in the top level directory use v2. 

I've tried looking at the project using an IDE, [RStudio](https://rstudio.com/products/rstudio/). I was expecting a structure or ordering to the R files from  `newcovid.Rproj`, but it doesn't do that. It does allow you to inspect the data files in `covidm_for_fitting/data` which are in a binary format.

For top level .R files, I've tried:

 * `Rscript data_pre_processing.R` which generates `fitting_data/processed-data-2021-01-06.qs`
 * `Rscript prepare_gm_analysis.R` which fails with `could not find function "CreateCache"`
 * `Rscript lockdown_analysis_region.R` fails with `Error in ogcode("*", "gmcty") : Not implemented`
 * `Rscript cog_analysis.R` fails with `could not find function "CreateCache"`
 * `Rscript projections_setup.R` which seems to work
 * `Rscript fit.R` which builds the model v2 in C++ I think and fails with `Error in cpp_chgI(TRUE) : could not find function "cpp_chgI"`

I'm at a loss at to what needs running first. Suspect there's a config file I need or something?