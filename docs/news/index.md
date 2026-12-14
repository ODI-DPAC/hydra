# News

Change notices, upgrades, outages and new features, newest first. Major upgrades have their own pages under [Cluster upgrades](upgrades/index.md).

## 2026

<a id="2026-12-16"></a>**December 16.** Hydra's login nodes and the RStudio Server proxy are being updated on Wednesday December 16 and Thursday December 17. We will update hydra-login01 and hydra-login02 one at a time, so please use the other node if one does not answer. The RStudio Server at galaxy.si.edu/R4 cannot be reached while its proxy is updated, but R sessions on it will keep running.

<a id="2026-10-19"></a>**October 19.** The Hydra user documentation is now at https://computing.si.edu/hydra/ and supersedes the pages on the Confluence wiki. The Confluence documentation and any other Hydra documentation sites will soon redirect to https://computing.si.edu/hydra/.

<a id="2026-08-25"></a>**August 25.** GPU jobs that request more CPU slots than GPUs, such as `-pe mthread 4 -l gpu,ngpus=1`, now start as soon as the GPUs and CPUs they request are free. A bug in the job scheduler caused these jobs to erroneously wait while GPUs were free, or be rejected with "no suitable queues". See [details](../software/gpus.md).

<a id="2026-05-15"></a>**May 15.** Disaster-recovery backups of /home and /data to the cloud resumed, ending the pause noted on December 5, 2025. Snapshots were not affected and remain the way to recover a deleted or overwritten file. See [details](../storage/backups.md).

## 2025

<a id="2025-12-16"></a>**December 16.** The production RStudio server was upgraded with an updated OS and R version. See [RStudio](../interactive/rstudio.md).

<a id="2025-12-08"></a>**December 8.** QSubGen now includes virtual memory and GPU options. `qstat+` has new sorting and limiting options.

<a id="2025-12-05"></a>**December 5.** Scrubbing of files older than 180 days on the public disks resumes Sunday Dec 7; it had been suspended before the move to Ashburn. See [Scrubber](../storage/scrubber.md). Disaster-recovery backups of `/home` and `/data` to the cloud are paused pending an accounting issue; the NetApp filer holding them is unaffected and snapshots still work.

<!-- Newest entry at the top of the newest year. One bold date per entry, one to three sentences, link to the page with the details. When a year gets long, move it to its own file and link it from here. -->
