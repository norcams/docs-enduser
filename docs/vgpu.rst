==============================================
Virtual GPU Accelerated instance (vGPU)
==============================================

Last changed: 2026-12-01

.. NOTE::
   The NAIC orchestrator is temporarily unavailable. For alternative
   solutions for short lived vGPU instances in NREC for AI/ML tasks,
   please `contact support`_

.. WARNING::
   **Instance disk robustness**

   In the vGPU service, the instance disk (also known as the OS disk) is
   stored on local storage on the hypervisor. This maximises I/O
   performance, but at the cost of robustness: a catastrophic disk
   failure means the instance disk is lost.

   Disk health monitoring mitigates this risk, but it remains higher
   than for central storage, which is more redundant. Keep anything you
   cannot afford to lose on central storage, i.e. in volumes.

.. contents::

.. _apply for an vGPU project: https://request.nrec.no/
.. _support page: support.html
.. _contact support: support.html
.. _NVIDIA Container Toolkit: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
.. _Norwegian AI Cloud: https://naic.no

This document describes the use of Virtual GPU (vGPU) accelerated
instances in NREC.


Access Policy
-------------

This is based on estimated life span of the vGPU instance:

* Short lived vGPU instances in NREC for AI/ML tasks are provided by
  `Norwegian AI Cloud`_ (NAIC). To apply, please contact
  support@naic.no.

* For vGPU instances required to run for a longer duration (maximum 6
  months), `apply for an vGPU project`_.

In general, we want "pure" vGPU projects for easier resource
control. The vGPU resources must be used. Having instances running
idle is not acceptable in the vGPU infrastructure. Please remember to
delete the instance when it's no longer needed.

.. NOTE::
  You will not be able to add vGPU resources to an existing non-vGPU project

If you paid for the hardware yourself, we will not interfere in
whether non-needed instances are deleted. For any inquiries, please
use the normal support channels as described on our `support page`_.

Hardware
--------

The hypervisors providing the vGPU resources have CPU and GPU of the
following types:

+----------------------------------------+---------------------------------+---------+---------+
|Central Processing Unit (CPU)           |Graphical Processing Unit (GPU)  |VRAM     | Region  |
+========================================+=================================+---------+=========+
|Intel Xeon Gold 5215 CPU @ 2.50GHz      |NVIDIA Tesla V100 PCIe           |16 GiB   |BGO      |
+----------------------------------------+---------------------------------+---------+---------+
|Intel Xeon Gold 6226R CPU @ 2.90GHz     |NVIDIA Quadro RTX 6000 PCIe      |24 GiB   |OSL      |
+----------------------------------------+---------------------------------+---------+---------+
|Intel Xeon Gold 6248R CPU @ 3.00GHz     |NVIDIA Quadro RTX 6000 PCIe      |24 GiB   |OSL      |
+----------------------------------------+---------------------------------+---------+---------+
|Intel(R) Xeon(R) Silver 4410Y @ 2.00GHz |NVIDIA L40S                      |48 GiB   |BGO      |
+----------------------------------------+---------------------------------+---------+---------+
|Intel(R) Xeon(R) Silver 4410Y @ 2.00GHz |NVIDIA L40S                      |48 GiB   |OSL      |
+----------------------------------------+---------------------------------+---------+---------+

Flavors
-------

We provide the following flavor configurations for Virtual CPU cores,
main memory, physical disk storage space and virtual GPU type and
memory:

+---------------------------+--------------+---------+---------+-------------+------------------+
|Flavor name                |vCPU cores    |Disk     |Memory   |vGPU         |Region            |
+===========================+==============+=========+=========+=============+==================+
|vgpu.m1.large              |2             |50 GB    |8 GiB    |V100 8 GiB   |BGO               |
|                           |              |         |         +-------------+------------------+
|                           |              |         |         |RTX 6000 12  |OSL               |
|                           |              |         |         |GiB          |                  |
+---------------------------+--------------+---------+---------+-------------+------------------+
|vgpu.m1.xlarge             |4             |50 GB    |16 GiB   |V100 8 GiB   |BGO               |
|                           |              |         |         +-------------+------------------+
|                           |              |         |         |RTX 6000 12  |OSL               |
|                           |              |         |         |GiB          |                  |
+---------------------------+--------------+---------+---------+-------------+------------------+
|vgpu.m1.2xlarge            |8             |50 GB    |32 GiB   |V100 8 GiB   |BGO               |
|                           |              |         |         +-------------+------------------+
|                           |              |         |         |Quadro       |OSL               |
|                           |              |         |         |RTX6000 12   |                  |
|                           |              |         |         |GiB          |                  |
+---------------------------+--------------+---------+---------+-------------+------------------+
|g1.rtx6k_turing.24g.8xlarge|32            |200 GB   |500 GiB  |Quadro       |OSL               |
|                           |              |         |         |RTX6000 24   |                  |
|                           |              |         |         |GiB          |                  |
+---------------------------+--------------+---------+---------+-------------+------------------+
|gr1.L40S.24g.4xlarge       |16            |100 GB   |120 GiB  |L40s 24 GiB  |BGO (NAIC mostly) |
|                           |              +---------+         +             +------------------+
|                           |              |200 GB   |         |             |OSL (NAIC only)   |
+---------------------------+--------------+---------+---------+-------------+------------------+

.. NOTE::
  The L40s flavors are mainly provided for short lived instances through NAIC

Prebuilt images
---------------

The NREC Team provides prebuilt images with the vGPU driver already installed. We
strongly recommend using these, as vGPU drivers are not publicly available. These
images become available to your project when you are granted access to the vGPU
resources.

+------------------+-----------------------+
| Distribution     | Image name            |
+==================+=======================+
| Ubuntu 22.04 LTS | vGPU Ubuntu 22.04 LTS |
+------------------+-----------------------+
| Ubuntu 24.04 LTS | vGPU Ubuntu 24.04 LTS |
+------------------+-----------------------+
| Ubuntu 26.04 LTS | vGPU Ubuntu 26.04 LTS |
+------------------+-----------------------+
| Alma Linux 9.x   | vGPU Alma Linux 9     |
+------------------+-----------------------+
| Alma Linux 10.x  | vGPU Alma Linux 10    |
+------------------+-----------------------+


vGPU type
---------

Only the vGPU Compute Server type is available, so vGPU for graphics acceleration
and visualization is not available.


vGPU software product version
-----------------------------

The current version of the NVIDIA Grid Software is 19 (driver 580 series). When
the product version in the NREC infrastructure is upgraded, an upgrade of the
software in the running instances may be required. We will provide information
on how to upgrade running instances when necessary.


Testing basic vGPU funtionality
-------------------------------

When you login to your newly created vGPU instance, you can verify that the
vGPU device is present:

.. code-block:: console

  $ sudo lspci | grep -i nvidia
  06:00.0 VGA compatible controller: NVIDIA Corporation TU102GL [Quadro RTX 6000/8000] (rev a1)

From this output it seems like you have got the whole PCIe card. However, running
the vGPU software reveals that you have only got a partition of the card:

.. code-block:: console

  $ nvidia-smi
  +-----------------------------------------------------------------------------------------+
  | NVIDIA-SMI 580.159.03             Driver Version: 580.159.03     CUDA Version: 13.0     |
  +-----------------------------------------+------------------------+----------------------+
  | GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
  | Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
  |                                         |                        |               MIG M. |
  |=========================================+========================+======================|
  |   0  GRID RTX6000P-24Q              On  |   00000000:06:00.0 Off |                    0 |
  | N/A   N/A    P0            N/A  /  N/A  |   17506MiB /  24576MiB |      0%      Default |
  |                                         |                        |                  N/A |
  +-----------------------------------------+------------------------+----------------------+
  
  +-----------------------------------------------------------------------------------------+
  | Processes:                                                                              |
  |  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
  |        ID   ID                                                               Usage      |
  |=========================================================================================|
  |    0   N/A  N/A           58470      C   ...nux/forge-neo/venv/bin/python      17505MiB |
  +-----------------------------------------------------------------------------------------+

Now that we have verified that the vGPU is available and ready for use, we
are ready to install software that can utilize the accelerator. Only the drivers
are preinstalled in the NREC provided images.


Installation of CUDA libraries
------------------------------

.. WARNING::
   Do not use the package repositories provided by NVIDIA to install CUDA libraries.
   The dependency chain in these repositories forces the installation of generic
   NVIDIA display drivers witch removes the vGPU drivers provided by the NREC Team.
   Only install drivers and driver updates provided by the NREC Team.

Now head over to the download page on the NVIDIA DEVELOPER website and select **Platform and Tools** → **CUDA Toolkit**. 
Select **Linux** → **x86_64** → *[Your distribution]* → *[Your version]* → **runfile (local)**.
Download and install the package, installing only the CUDA libraries, excluding the driver,
but including samples for this example:

.. code-block:: console

  $ curl -O https://developer.download.nvidia.com/compute/cuda/12.2.2/local_installers/cuda_12.2.2_535.104.05_linux.run
  $ chmod +x cuda_12.2.2_535.104.05_linux.run
  $ sudo ./cuda_12.2.2_535.104.05_linux.run --silent --no-drm --samples --toolkit

After a while the installation is finished. Next step is to install a compiler
and test one of the samples. For Alma Linux 8 we install the compiler with yum:

.. code-block:: console

  $ dnf install -y gcc-c++

In Ubuntu we use apt-get:

.. code-block:: console

  $ apt-get install 'g++'

Finally run some provided demo applications to verify the system.

.. code-block:: console

  $ /usr/local/cuda/extras/demo_suite/deviceQuery
  $ /usr/local/cuda/extras/demo_suite/bandwidthTest

The commands should both produce output showing it find a GPU device.

Leverage vGPU support for containers
------------------------------

In order to leverage vGPU for containers, you need to install the `NVIDIA Container Toolkit`_.
The NVIDIA Container Toolkit allows users to build and run GPU accelerated containers.
The toolkit includes a container runtime library and utilities to automatically configure containers to leverage NVIDIA GPUs.

Install with Apt
~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Configure the production repository:

.. code-block:: console

   $ curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
     && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
     sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
     sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

2. Update the packages list from the repository:

.. code-block:: console

   $ sudo apt-get update

3. Install the NVIDIA Container Toolkit packages:

.. code-block:: console

   $ sudo apt-get install -y nvidia-container-toolkit

Install with Yum or Dnf
~~~~~~~~~~~~~~~~~~~~~~~~~~

1. Configure the production repository:

.. code-block:: console

   $ curl -s -L https://nvidia.github.io/libnvidia-container/stable/rpm/nvidia-container-toolkit.repo | \
     sudo tee /etc/yum.repos.d/nvidia-container-toolkit.repo

2. Install the NVIDIA Container Toolkit packages:

.. code-block:: console

   $ sudo dnf install -y nvidia-container-toolkit

Configure Docker to use Nvidia driver
~~~~~~~~~~~~~~~~~~~~~~~~~~

Configure the container runtime by using the nvidia-ctk command, and then restart the Docker daemon:

.. code-block:: console

   $ sudo nvidia-ctk runtime configure --runtime=docker
   $ sudo systemctl restart docker

**Rootless mode:**

To configure the container runtime for Docker running in Rootless mode, follow these steps:

1. Configure the container runtime by using the nvidia-ctk command:

.. code-block:: console

   $ nvidia-ctk runtime configure --runtime=docker --config=$HOME/.config/docker/daemon.json

2. Restart the Rootless Docker daemon:

.. code-block:: console

  $ systemctl --user restart docker

3. Configure /etc/nvidia-container-runtime/config.toml by using the sudo nvidia-ctk command:

.. code-block:: console

   $ sudo nvidia-ctk config --set nvidia-container-cli.no-cgroups --in-place

Running a Sample Workload with Docker and vGPU
~~~~~~~~~~~~~~~~~~~~~~~~~~

After you install and configure the toolkit and install an NVIDIA GPU Driver, you can verify your installation by running a sample workload.

* Run a sample CUDA container:

.. code-block:: console

   $ sudo docker run --rm --runtime=nvidia --gpus all ubuntu nvidia-smi

Your output should look similar to the following:


.. code-block:: console

   +---------------------------------------------------------------------------------------+
   | NVIDIA-SMI 535.216.01             Driver Version: 535.216.01   CUDA Version: 12.2     |
   |-----------------------------------------+----------------------+----------------------+
   | GPU  Name                 Persistence-M | Bus-Id        Disp.A | Volatile Uncorr. ECC |
   | Fan  Temp   Perf          Pwr:Usage/Cap |         Memory-Usage | GPU-Util  Compute M. |
   |                                         |                      |               MIG M. |
   |=========================================+======================+======================|
   |   0  GRID P40-12Q                   On  | 00000000:05:00.0 Off |                  N/A |
   | N/A   N/A    P8              N/A /  N/A |    388MiB / 12288MiB |      0%      Default |
   |                                         |                      |             Disabled |
   +-----------------------------------------+----------------------+----------------------+

   +---------------------------------------------------------------------------------------+
   | Processes:                                                                            |
   |  GPU   GI   CI        PID   Type   Process name                            GPU Memory |
   |        ID   ID                                                             Usage      |
   |=======================================================================================|
   |  No running processes found                                                           |
   +---------------------------------------------------------------------------------------+


Upgrading the instance drivers
------------------------------

The drivers of the hypervisor (the physical host containing the GPU cards the
instances utilizes) and those of the instances themselves, must correspond. Thus
the instances must have new drivers installed whenever the host is upgraded. We
attempt to minimize the number of such occurences, but for instance new kernels
might require updated drivers from the hardware vendor. All our GOLD offerings
have the up-to-date and correct version pre-installed, but any existing
instances must be updated as well. When this is the case, the users of any such
affected instance are notified and referred to this section for instructions on
how to perform this action.

In order to update or reinstall the vGPU drivers we need to determine
the newest installed kernel and build the driver for this kernel
version. Below are shell script snippets for Ubuntu and AlmaLinux,
which you can simply cut and paste and run in your instance to make
this work.

.. code-block:: bash

  # Get latest NVIDIA GRID package and build with dkms
  cd /tmp
  curl -O https://download.iaas.uio.no/nrec/nrec-resources/files/nvidia-vgpu/linux-grid-latest
  chmod +x linux-grid-latest
  sudo ./linux-grid-latest --dkms --no-drm -n -s

  # Clean up
  rm -f ./linux-grid-latest

If driver installation fails due to already loaded nvidia kernel
module(s), you can try to uninstall the existing driver first by using
the downloaded script with ``--uninstall``::

  ./linux-grid-latest --uninstall

followed by a reboot. Then try the above shell snippet again to
install the driver. After driver installation has completed, you may
need to reboot the instance.

Verify that the driver works by running **nvidia-smi**. The output
should look like the example below (it varies slightly between the OSL
and BGO regions):

.. code-block:: console

  $ nvidia-smi
  +-----------------------------------------------------------------------------------------+
  | NVIDIA-SMI 580.159.03             Driver Version: 580.159.03     CUDA Version: 13.0     |
  +-----------------------------------------+------------------------+----------------------+
  | GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |
  | Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |
  |                                         |                        |               MIG M. |
  |=========================================+========================+======================|
  |   0  GRID RTX6000P-12Q              On  |   00000000:06:00.0 Off |                    0 |
  | N/A   N/A    P0            N/A  /  N/A  |       1MiB /  12288MiB |      0%      Default |
  |                                         |                        |                  N/A |
  +-----------------------------------------+------------------------+----------------------+

  +-----------------------------------------------------------------------------------------+
  | Processes:                                                                              |
  |  GPU   GI   CI              PID   Type   Process name                        GPU Memory |
  |        ID   ID                                                               Usage      |
  |=========================================================================================|
  |  No running processes found                                                             |
  +-----------------------------------------------------------------------------------------+

After running the shell snippet you may need to reboot the instance.


Checking license status and getting client token
------------------------------------------------

Status via nvidia-smi
~~~~~~~~~~~~~~~~~~~~~

This is how you can check the NVIDIA gridd license status:

.. code-block:: none

  nvidia-smi -q | grep 'License Status'

Example output if you have a valid license:

.. code-block:: console

  $ nvidia-smi -q | grep 'License Status'
    License Status   : Licensed (Expiry: 2024-10-19 6:51:17 GMT)

Example output if you do not have a valid license:

.. code-block:: console

  $ nvidia-smi -q | grep 'License Status'
    License Status                    : Unlicensed

Status via nvidia-gridd service
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Another way to check the license status is to look at the nvidia-gridd
service:

.. code-block:: none

  sudo systemctl status nvidia-gridd

Example output if you have a valid license:

.. code-block:: console

  $ sudo systemctl status nvidia-gridd
  Oct 18 07:03:40 vgpu-test nvidia-gridd[2388]: Acquiring license. (Info: lisens88.uib.no; NVIDIA RTX Virtual Workstation)
  Oct 18 07:03:42 vgpu-test nvidia-gridd[2388]: License acquired successfully. (Info: lisens88.uib.no, NVIDIA RTX Virtual Workstation; Expiry: 2024-10-19 7:3:42 GMT)

Example output if you do not have a valid license:

.. code-block:: console

  $ sudo systemctl status nvidia-gridd
  Oct 18 06:55:46 vgpu-test nvidia-gridd[1985]: Unable to fetch the client configuration token file

Download client token
~~~~~~~~~~~~~~~~~~~~~

If you do not have a client token then you can fetch it and restart
nvidia-gridd service:

#. First set the region variable:

   .. code-block:: bash

     region=<region>

   Set to either ``bgo`` or ``osl``.

#. Get the new token:

   .. code-block:: bash

     sudo curl https://download.iaas.uio.no/nrec/nrec-resources/files/nvidia-vgpu/${region}-client-token-latest \
               -o /etc/nvidia/ClientConfigToken/client-token

#. Check the status of the service:

   .. code-block:: bash

     sudo systemctl status nvidia-gridd

#. You can choose to wait for the nvidia-gridd service to recognize
   there now is a valid token file or restart the service:

   .. code-block:: bash

     sudo systemctl restart nvidia-gridd

   If all is okay, then the output could loook something like this:

   .. code-block:: none

     Oct 18 06:58:26 vgpu88 nvidia-gridd[1985]: NLS initialized
     Oct 18 06:58:26 vgpu88 nvidia-gridd[1985]: Acquiring license. (Info: lisens88.uib.no; NVIDIA RTX Virtual Workstation)
     Oct 18 06:58:28 vgpu88 nvidia-gridd[1985]: License acquired successfully. (Info: lisens88.uib.no, NVIDIA RTX Virtual Workstation; Expiry: 2024-10-19 6:58:28 GMT



Known issues
------------

* Drivers: you should use the official NREC vGPU images with preinstalled
  drivers. These drivers must not be changed or updated without instructions
  from the NREC Team. Specifically; never install stock NVIDIA Drivers found
  on the NVIDIA web page or those drivers found in the CUDA repositories.
  Those drivers do not support vGPU and will break the vGPU functionality.
  If you do not have access to the NREC vGPU images, please
  `contact support`_ and ask for access.

* Starting more than one instance with vGPU at the same time might result
  in some of them ending in an error state. This can be solved by deleting
  them and try to starting again. We recommend only starting one at the
  time to avoid this bug.
