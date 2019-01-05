This are the instructions to hack more/other samples to the exciter mallet knob.
If you follow the steps here and especially on the dev-environment pages you should not have any problems.
If you do this the first time and dont have a vagrant image ready yet you should have your first hex files within an hour.
Once you are up and running you might need only 5 Minutes to build a new file if you have your samples ready.

We can add more samples or replace the ones in the sample folder and build a new resource file from that.
Then we just build the hex or wav file and download it to the module.  
I suggest to first try to just do a replace and if that works fine then add more samples.

A few things we should keep in mind:

*  A:

We will build one file from all samples and the samples will be then selectable from the Mallet knob.
If two samples are next to each other they can be mixed together!
That means think about what samples you want to mix together later and what would sound nice to you and then rename the samples in the order you wish.

* B:

We are writing to the internal flash so we have limited space there.
Use small/basic samples if you want to have alot of them. 
But large samples will work too its best to experiment around a bit.

* C:

The knob is pretty small that means dialing in the samples is pretty painful if you use alot of them.
Dont use to many samples or use the CV in with a attenuater knob or something like that maybe put a larger knob on the Mallet :P.

Things needed:

1. 

Vagrant Environment:
https://github.com/pichenettes/mutable-dev-environment

2. 

Elements Module (or you can run the test scripts and create wav files to preview your changes).

3. 

Wav Samples in 16 bit 44khz mono.

   (I used Audacity for this task.)

4. 
STLinkV2 or similar debugger/programmer.
Alternatively you can compile a wav file and download the firmware via Audio.

Lets begin:

1.

As first step you should get your Vagrant env up and running as explained on https://github.com/pichenettes/mutable-dev-environment if not already done and make sure it works as expected and you can compile.
This is a pretty easy task but will take some time the first time as the env needs to be built and you clone the files etc. 

2.

To prepare your samples use some editor like audacity and drag n drop all samples from the folder ...\mutable-dev-environment\eurorack-modules\elements\samples
Now you can replace those samples or add new samples if you stick to the naming convention and then just export all the new or edited samples back to the folder.
As explained the order of the filenames will be responsible for the mixing you can only mix the ones next to each other together.
If you replace the existing files and dont add more samples then please skip to step 3 now.

2. a:

If you "add" more sample files you will have to tell a python script what you want to do with the extra files.
Also for the compiler part the exciter.cc file should know what it has to do with the knob and the samples.

go to ...\mutable-dev-environment\eurorack-modules\elements\resources open the "samples.py" file with a text editor.

change: 

"for i in xrange(1, 10):"

add the 10 to the number of samples you added (we call the total number of samples x to make it a bit easier for me ^^) and enter that number where the "10" stands or if you now have 20 samples inside the folder including the noise sample then just put a 20 there:

"for i in xrange(1, x):"

So for my example with 20 files in the folder it will be:

"for i in xrange(1, 20):"


2. b:

Go to the folder ...\mutable-dev-environment\eurorack-modules\elements\dsp open the file exciter.cc.

change:

float index = (1.0f - parameter_) * 8.0f;

Here we need X-2 so in my example with 20 files it would be a 18.0f now:

float index = (1.0f - parameter_) * 18.0f;

then change:  

MAKE_INTEGRAL_FRACTIONAL(index);
  if (index_integral == 8) {
    index_integral = 7;
    index_fractional = 1.0f;
  }

for the example with 20 files I changed the 8 to 18 and the 7 to 17 so x-2 and x-3:

  MAKE_INTEGRAL_FRACTIONAL(index);
  if (index_integral == 18) {
    index_integral = 17;
    index_fractional = 1.0f;
  }

Save the files!

You now told the python script how many files to process for the resources file.
You told the compiler to use those samples on the exciter Mallet knob.

3.

When your samples are ready inside the Samples folder its time to start up the Vagrant image with "vagrant up" if not already running and do the "vagrant ssh" to logon.

Make sure the old resources file and the old hex files are deleted in case you have already built some otherwise you will get an error at the next step.
Go to ...\mutable-dev-environment\eurorack-modules\elements and delete the file resources.cc.
And clean the build folder ...\mutable-dev-environment\eurorack-modules\build for the next build to happen.

4.
Inside the Vagrant VM:

Build the resources file with: touch elements/resources/resources.py && make -f elements/makefile resources
 
(vagrant@vagrant-ubuntu-trusty-64:/vagrant/eurorack-modules$ touch elements/resources/resources.py && make -f elements/makefile resources)

Wait for the build to complete...

You should now find a new resources.cc file inside the elements folder.

5.

Compile the bootloader and Firmware (if you already have a bootloader compiled inside the build folder then you can skip step a but step b will fail if no bootloader can be found, more detail about those commands can be found at https://github.com/pichenettes/mutable-dev-environment):

a:

make -f elements/bootloader/makefile hex

b:

Hex:

make -f elements/makefile

or a WAV file if you prefer the built-in audio updater:

make -f elements/makefile wav


you should now find new files inside ...\mutable-dev-environment\eurorack-modules\build\elements

depending on hex or wav you can follow the usual instructions for STLink or the built-in audio updater.\ and download your hacked firmware to the elements module. 

If your STlink App on windows does not run then just do a "vagrant halt" so the VM releases the USB devices and restart STlink.

Congratz and have fun with your personalized Mallet section!