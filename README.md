# chroma_removal
chroma_removal_workflowusing_wan_and_seedvr
seed vr and vace 2.1upscaler
this wf will do chroma removal and replace background footage  

1. remove chroma from footage and replace it with background sequence which we will provide we do not need to worry about any resolution and frame range mismatch because it will take main chroma footage as hero 
   it will adjust the footage according to main chroma footage


****WIP:-things will be added in some time**** 
1. will create an comfy app version for this, so more convenient it will be 
2. will also add optimized tool for character enhacement here like increasing any body features like biceps,abs etc 
3. also add a tool to generate background directly here in same workflow no need to search for bgs anymore 



why it is different from available chroma removal workflow :-
1. made on comfy cloud so it's portable anyone access to internet can open and use it no need to download models models used are available in comfy cloud 
2. runs faster because it only uses vace we convert input in less then 1k which wan vace suppports   
3. we are using seed vr to upscale the output later according to input video 
4. if background video is not available it will automatically analyse foreground scene and will generate a suitable background using ltx2.3
5. we can use image sequence/any video format available for fg/bg (will add in some time ,it needs custom deployment)
