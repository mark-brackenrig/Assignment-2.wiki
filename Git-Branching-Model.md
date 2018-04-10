## Document Purpose
This document outlines the branching model to be used for the STDS group assignment. You have two choices, a very basic model, or using the GitFlow branching model which is standard in the industry.

## Simple Model
Use RStudio to manage your git workflow. Make sure you are integrating your code regularly (i.e. daily) with others so you can avoid having to do large integration work if someone else has committed code before you have.
You can commit directly to master, and push to master. Ideally it would be nice to use a branch, then merge the branch back into master (not locally but via a pull request on github.com)

## GitFlow from Command Line

If you want to use Git at the command line then it is essential to get a more detailed background of the GitFlow branching model here: http://nvie.com/posts/a-successful-git-branching-model/

Conceptually, when creating a change, create a feature branch off develop. Commit daily. Pull from develop and integrate daily. When your feature is finished push to develop. 

Because we have no need for production-ising, we can still use the same concept and do feature branches from master (i.e. ignore develop branch altogether).l 

## GitFlow the easy way with SourceTree

The easiest way to use GitFlow is to use Source Tree by Atlassian. It has GitFlow built in. When you first clone your repository you must intilize GitFlow by clicking on the GitFlow button. This will immediately set up a develop branch alongside the master. Everytime you need to create a feature branch you can click on the GitFlow button again and click the type of branch you want to create. 

## What happens if someone has committed code on the same file before me?

GitHub will prevent you from overriding another persons work if you are working on the same file. The first person to commit will be saved to origin (GitHub). The second person who wishes to push their commit to origin will be shown an error message their branch is out of date. To remedy this you will need to "Pull" from origin into your branch. This will bring down the first persons change.

You will have 2 possible outcomes from doing this; either an automatic merge (i.e. you have not changed code in the same area of the same file being worked on) or you will have a conflict merge in which you will have to resolve the merge manually. To resolve the merge manually you need to look at the code change that the first person did and assess the impact of what they have done. **At this point it is recommended to talk to that person and resolve it together** so that you have a shared understanding of the integration of both your code. Once this merge is complete, you can commit your code and push back to origin.
