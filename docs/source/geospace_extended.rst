Geospace Extended
==================

.. _Changing IM Models:

Changing IM Models
----------------

While BATSRUS and Ridley_serial are the only GM and IE components currently
supported by the SWMF, there are several different IM components that can be 
used. The currently supported IM components are RCM2, CIMI, HEIDI, and RAM-SCB.
Something to keep in mind when running these models is that non-RCM models will
usually need some additional data files not provided in their own git 
repositories. These files are available in the SWMF_data repository. To clone
this data and link it to the model that needs it, you can run the following 
command:

.. code-block:: console

   $ git clone git@github.com:SWMFsoftware/SWMF_data.git
   $ cd /path/to/SWMF/IM/Model
   $ ln -s /path/to/SWMF_data/IM/Model/data

For example, to link CIMI to its data, assuming you have the SWMF installed in 
your home (~) directory, you would run the following commands:

.. code-block:: console

   $ cd ~
   $ git clone git@github.com:SWMFsoftware/SWMF_data.git
   $ cd SWMF/IM/CIMI
   $ ln -s ~/SWMF_data/IM/CIMI/data

If this linking is done correctly, whenever a run directory is set up for a
model that requires these extra files, these files will automatically be put
where they are needed for running the model. 

.. note:: 
    These files will be put into any new run directory, but they will not be
    automatically copied into current run directories. If you have an existing 
    run directory that is not working due to missing these data files, you 
    will need to manually copy them into the run directory IM folder.

Similar to running standard geospace, it is recommended to build a desired run
starting from an already constructed PARAM.in

.. _CIMI:

CIMI
~~~~~~~~~~~~~~~

The Comprehensive Inner Magnetosphere Ionosphere (CIMI) model is a 
bounce-averaged kinetic model of the inner magnetosphere based on an ionospheric
grid. This is similar to how RCM functions, but with an additional dimension
added that allows for the resolution of particle pitch angles. 

CIMI supports the most functionality of any supported inner magnetosphere model.
CIMI has coupling with GM for single fluid/temperature, electron pressure,
anisotropic pressure, multispecies, and multifluid coupling. CIMI has coupling
with IE that supports the Inner Magnetosphere Precipitation (IMP) model detailed
below.

To run CIMI, it is recommended to start with one of the three CIMI PARAM.ins
in Param/SWPC. PARAM.in_cimi_init is the newest, and contains certain newer 
PARAM settings that the multispecies and PWOM multispecies PARAM.ins do not.
If multispecies or multifluid is desired, combining the important settings from
two different PARAM.ins is the best option.

.. _IMP:

IMP
----------

The Inner Magnetosphere Precipitation (IMP) model is the new state of the art
auroral precipitation model. IMP is set up in an IM model agnostic way, meaning
that any IM model that provides precipitation as an output can be used as the 
driver of diffuse precipitation. For the models discussed above, CIMI and 
RAM-SCB are the most logical choices, as their electrons are kinetic, and 
wave diffusion is implemented to scatter electrons into the loss cone. The
primary testing of IMP has been performed with CIMI.

For an easy starting place, base any run PARAM.in file you use on 
SWMF/Param/SWPC/PARAM.in_cimi_init. This PARAM is already set up to use a 
generally recommended configuration with IMP, and is tested nightly. An 
alternative with slightly different and newer settings is located at
https://github.com/spacecataz/swmf_runfiles/imp_dev/PARAM.in_imp.

To set this up manually, use the following information:

The IMP model can be selected in the IE section of any PARAM.in file using the 
command:

.. code-block:: console

    #AURORA
    T           DoUseAurora
    IMP         NameAurMod

Using IMP also necessitates IM-\>IE coupling, as the diffuse precipitation is
provided by the IM model. An IM model must be enabled, which generally means 
that IMP can only be used during the time accurate portion of a standard 
geospace run. To turn this on, in the CON level of the PARAM (outside any 
#BEGIN_COMP #END_COMP pairs), add or change existing coupling between IM and IE
to the following:

.. code-block:: console

    #COUPLE2
    IE      NameComp1
    IM      NameComp2
    -1      DnCouple
    5.      DtCouple

It is recommended to have all coupling frequencies between GM, IE, and IM 
equivalent when using imp, as their processes are highly interconnected, and
a difference in the coupling frequencies can cause artifacting in results.

If #COUPLEORDER is used, it is also necessary to add the additional coupling
to the list. For example, if only GM, IE, and IM are used, this would result
in 6 total couplings after IM-\>IE coupling is added.

.. _Particle Tracking:

Particle Tracking 
------------------

.. note::
    This section is under active development. 
    
.. _Plasmasphere:

Plasmasphere
------------

.. note::
    This section is under active development. 

.. _Embedded Particle In Cell:

Embedded Particle In Cell
-------------------------

.. note::
    This section is under active development.

.. _Upper Atmosphere:

Upper Atmosphere
----------------

The primary UA model used in the SWMF is the Global Ionosphere Thermosphere 
Model (GITM)

.. note::
    This section is under active development.

.. note::
    IMP coupling is set up with GITM, but is not yet detailed here. For more 
    info, reach out to arigott@umich.edu or abukowsk@umich.edu.

.. _Polar Wind:

Polar Wind
----------

.. note::
    This section is under active development.

.. _Radiation Belt:

Radiation Belt
--------------

.. note::
    This section is under active development.


