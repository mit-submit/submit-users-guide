Best practices
--------------

.. tags:: Slurm

SubMIT is a shared tool. As such, you are responsible for setting up your work to properly use the resources available to you through SubMIT. This section covers a few examples of avoidable problems. 

Use batch submission systems to scale up your workflow
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The submit machines are powerful servers. However, if your jobs will take longer than approximately 15 minutes, then it is better to submit them through a batch system. Additionally, if you want to analyze many files, batch systems should be used. On SubMIT, we provide use for both `HTCondor <https://research.cs.wisc.edu/htcondor/>`_ and `Slurm <https://slurm.schedmd.com/documentation.html>`_. Setting up these tools will allow you to scale out your tools and will also prevent clutter on the submit machines. There are simple examples on how to use these batch submission systems later in this guide.

Avoid massive parallel access of a single file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When many jobs read the same file at once, they compete for I/O bandwidth. Where possible, divide the input files among jobs or stagger reads of a shared file.

.. _do-not-directly-write-to-hadoop-spaces:

Remote transfers to Ceph storage
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

On SubMIT nodes, you can access your Ceph files under ``/ceph/submit/data``.
For remote transfers, use ``xrdcp`` or ``gfal-copy`` with the shared hostname.
In these examples, replace ``a/attila`` with the first letter of your SubMIT username and your username.

.. code-block:: sh

     # Use xrootd directly for fast IO
     xrdcp out.root root://submit-xrootd.mit.edu:1094//data/user/a/attila/out.root

     # Or through gfal
     gfal-copy "file://$PWD/out.root" root://submit-xrootd.mit.edu:1094//data/user/a/attila/out.root

If you are using xrootd for the first time, you will need to be added to the mapping. Please, contact submit-help via email (submit-help@mit.edu) to be added.

Be aware of your own data
~~~~~~~~~~~~~~~~~~~~~~~~~

Remove files you no longer need from your SubMIT storage areas. Use ``/scratch`` for temporary files and keep a separate copy of anything you will need later.

Software environments
~~~~~~~~~~~~~~~~~~~~~

SubMIT provides several tools in order to help you set up and configure your software environments to suit your needs. If possible, it is better to set up your environments through these tools rather than installing things on your own. There is a section later in this guide describing some of these tools.
