## General Resources for Jarvis on ESW 

### What is Jarvis? 
Jarvis is MRover's custom build system. It is the tool used to build and execute rover applications. After creating a simple `project.ini` file, an application may be built with the build command and executed with the exec command, regardless of language. 

### How to Use Jarvis
[Here](https://github.com/umrover/mrover-workspace/wiki/Jarvis-Build-System) is a link to the mrover-workspace tutorial on jarvis on your own computer. \
[Here](https://docs.google.com/presentation/d/1-RVp9lApPLUg6U1GVcNgMp2AMrCL2Z9mBoE7nhc2Z3g/edit#slide=id.g42f31d3c49_2_37) is a link to how to set up your own development environment outside of the embedded-testbench. \
[Here](https://docs.google.com/document/d/1CMIKfgnQZ2DZz51SFkP2fM-WW-ptEReKaGABHwAHZl0/edit#heading=h.rsts3h70usun) is a link to general problems with setting up your environment. \

In general, you will need to make sure your project is in the mrover-workspace, in either jetson or beaglebone, in it's own folder \
with the structure of \

jetson or beaglebone
<ul>
  <li>project_folder
    <ul>
      <li>project.ini</li>
      <li>src
        <ul>
          <li>__main__.py</li>
        </ul>
    </ul>
  </li>
</ul>

To build your application make sure you're in the mrover-workspace folder and type \
`./jarvis build [jetson or beaglebone]/<project folder>` \
If this fails, fix any issues. When this succeeds execute your program with \
`./jarvis exec [jetson or beaglebone]/<project folder>` \

See the mrover-workspace wiki with any jarvis problems. Also, for helping diagnose some, \
[here](https://docs.google.com/document/d/15wf-_J5DmFj0cXg4jj-SvYsYGTthzpAnfxJzLukAwLA/edit) is another useful page. 




