This page describes the purpose and assemblies of the aspirator stand.
<style>
* {
  box-sizing: border-box;
}

.column {
  float: left;
  width: 33.33%;
  padding: 5px;
}

/* Clearfix (clear floats) */
.row::after {
  content: "";
  clear: both;
  display: table;
}
</style>
<div class="row">
  <div class="column">
    <img src="https://github.com/tyhho/aspirator_stand/blob/master/images/AS_FrontView1.jpg" alt="Aspirator Stand Front View 1" width="100"> 
</div>
  <div class="column">
    <img src="https://github.com/tyhho/aspirator_stand/blob/master/images/AS_FrontView2.jpg" alt="Aspirator Stand Front View 2" width="100">
  </div>
  <div class="column">
    <img src="https://github.com/tyhho/aspirator_stand/blob/master/images/AS_BackView.jpg" alt="Aspirator Stand Back View" width="100">
  </div>
</div>


# Introduction
This aspirator stand is designed to aid researchers who have the need to pipette a layer of liquid that was fractionated by centrifugation - a process which often the demands the pipetting to be done slowly and stably so as to avoid perturbing the fractionated layers.

Usually, a researcher will use a plastic Pasteur pipette / pipetteman with a tip attached. He/she will hold it steady above the tube while keeping the pressure on the piston / bulb, gradually low it so that the tip is submerged at the layer of interest, and then slowly releasing the piston / bulb while trying not to introduce motion that would disrupt the layers and cause remixing of the fractionated layers. This is an exacting procedure that requires quite an amount of skill and training. It is especially painstaking if the researcher has multiple samples that need to be processed in the same manner. 

This aspirator stand attempts to overcome this issue by "decoupling" the vertical motion of the pipette and the suction of the layer into two physically and temporally independent steps. When the aspirator is used, the researcher first places the centrifuged tube onto the designated slot on the base and removes that cap. The researcher then attaches an exchangeable glass pipette to an adaptor, which hangs on the "lift" of the stand. The lift is held in place by magnets but can be slided up and down along a "magnetic rail". The top of the glass pipette is connected air-tight to the adaptor, then through a plastic tubing, to a syringe. Once the researcher set the Z-position of the glass pipette in place, he/she can then release hands from the "lift", and then pull the syringe to suck up the liquid layer of interest without perturbing the Z-motion. Finally, the researcher pushes the "lift" upward, removes the source tube and replaces it with a collection tube, pushes the "lift" down again, and then pushes the syringe such that the pipetted liquid layer empties into the collection tube.

The stand was primarily designed for a 15 mL Falcon centrifuge tube but should also work with a 50 mL Falcon centrifuge tube. To avoid cross contamination between samples and the tubings, a 22 µm filter is fitted between the adaptor and the tubing. This is identical to that most electronic pipette aids.

This invention was a response to a need mentioned in white blood cells extraction from whole blood, and has been successfully tested for that purpose.

## Customization
The initial workable design shown above considered the issue that the magnetic rail might not be high enough. This might happen if the liquid layer to pipette is located at the very top end of the tube. A quick solution would be to insert plastic stacks underneath the rail to shift the operable range of pipetting higher, as shown below. However, if a longer range is desired, users can purchase longer pieces of magnetic steel sheets and adjust the 3D files directly.

<a><img src="https://github.com/tyhho/aspirator_stand/blob/master/images/AS_FrontViewHigherRails.jpg" align="middle" width="300" ></a>

# Materials
* PLA Plastics for 3D Printing
* M5 x 25 mm machine Screws and Nuts
* 150 * 50 * 2mm 430 steel plate x 1
* 50 * 50 * 2mm 430 steel plate x 1
(note: the design could be modified to accommodate a single 300 * 50 * 2 mm steel plate, and any magnetic plates will do)
* 20 mm diameter * 4 mm (5 mm hole) Neodymium disc round magnet * 4
* 0.2 μm / 0.45 μm filter
* syringe with Luer lock
* ~ 30 - 50 cm plastic tubing
* connectors that join the filter and the Luer lock syringe to the plastic tubing

(note: for the last 4 items, any combinations of products from different bands are acceptable as long as the joins are air-tight)

# Assembly
Print all 

# Acknowledgement
Greg Sutton (University of Edinburgh) described the need in repetitive white blood cells extractions from multiple samples.

Rose Rae (iBioE, University of Edinburgh) came up with the idea of salvaging the silicone serological pipette holder from a broken pipette aid. Credits to her to make this stand feasible in the first place.

Dr. Logan Mackey (School of Chemistry, University of Edinburgh) provided access to a reliable 3D printing as well as materials, and set up print settings to yield the 3D parts shown here.