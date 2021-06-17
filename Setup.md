In order to use this toolbox, you'll need to organize your data as follows:

%    Expected folder hierarchy...
%     project  = Path to project folder
%     dir_raw  = Path to project binary data files (*.DAT)
%     dir_proc = Path to folder where all matlab files are saved
%     dir_zsc  = Path to project background scattering files
%     dir_inst = Path to project instrument information (Factory_zsc_[S/N].asc, InstrumentData.txt, lisst.ini, Ringarea_[S/N].asc)
%     dir_figs = Path to folder where figures will save to
%     dir_ctd  = Path to CTD data files, formatting defined by cfg.ctd_type
%     ---------------------------------------------------------------------
%     Example of expected folder hierarchy: organize data as follows
%       cfg.path.base\
%         LISST_sn4025_2018_exports_np_sr1812\ | (project)
%           background_scatter_files\          | (dir_zsc)
%           instrument_info\                   | (dir_inst)
%           raw\                               | (dir_raw)
%           proc\                              | (dir_proc)
%           figures\                           | (dir_figs)
%           ctd_files\                         | (dir_ctd)
%           submit\L0\                         | (dir_submit_L0)
%           submit\L1\                         | (dir_submit_L1)
%           submit\L2\                         | (dir_submit_L2)