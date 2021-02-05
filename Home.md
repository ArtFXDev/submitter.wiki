# Tractor Submitter from ArtFx

## How to send a job

You can send a job by opening the submitter from the pipeline shelf (see artfx pipeline).

You have to fill some field : 
 - Job name: This is the name with tractor will display to find you job.
 - Frames: The frames you want to render. This use frames pattern, see here for more detail.
 - Frame per task: The frame you want to render on each task (or blade-pc).
 - Pools: The pool of pc you wanna use (rackLinux, work ...)

When you done, click on render and the job will be submit if a message show "Job send !".

A preview of the submitter (can be change):
![preview submitter](./src/preview_submitter.PNG)

## How to follow my job

To see your job state, you need to go here: [http://tractor/tv/#](http://tractor/tv/#)

You will see the tractor dashbord. 
![preview submitter](./src/preview_job.PNG)

In this dashbord you can search for you job name.
When you find your job, the state is:
 - Gray for a job done, you can see your image on the output image folder
 - Green for a job active, the image is still in rendering process
 - Red for a job fail, the job fail, you can see the log by double-clicking on the failed task


