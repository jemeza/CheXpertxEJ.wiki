Welcome to the CheXpertxEJ wiki!
Traceback (most recent call last):
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File ".\run_chexpert.py", line 179, in <module>
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\spawn.py", line 105, in spawn_main
    nnClassCount, trMaxEpoch, PATH, 'frt', checkpoint = None, cfg = cfg)
  File "C:\Users\Esteban\Desktop\CS224N\CheXpertxEJ\materials.py", line 112, in train
    lossv1, lossv_each = CheXpertTrainer.epochVal(model, dataLoaderVal, optimizer, trMaxEpoch, nnClassCount, loss)
  File "C:\Users\Esteban\Desktop\CS224N\CheXpertxEJ\materials.py", line 185, in epochVal
    exitcode = _main(fd)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\spawn.py", line 114, in _main
    for i, (varInput, target) in enumerate(dataLoaderVal):
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\site-packages\torch\utils\data\dataloader.py", line 279, in __iter__
    prepare(preparation_data)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\spawn.py", line 225, in prepare
    return _MultiProcessingDataLoaderIter(self)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\site-packages\torch\utils\data\dataloader.py", line 719, in __init__
    _fixup_main_from_path(data['init_main_from_path'])
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\spawn.py", line 277, in _fixup_main_from_path
    w.start()
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\process.py", line 105, in start
    run_name="__mp_main__")
    self._popen = self._Popen(self)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\runpy.py", line 263, in run_path
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\context.py", line 223, in _Popen
    return _default_context.get_context().Process._Popen(process_obj)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\context.py", line 322, in _Popen
    pkg_name=pkg_name, script_name=fname)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\runpy.py", line 96, in _run_module_code
    return Popen(process_obj)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\popen_spawn_win32.py", line 65, in __init__
    mod_name, mod_spec, pkg_name, script_name)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\runpy.py", line 85, in _run_code
    reduction.dump(process_obj, to_child)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\reduction.py", line 60, in dump
    exec(code, run_globals)
  File "C:\Users\Esteban\Desktop\CS224N\CheXpertxEJ\run_chexpert.py", line 179, in <module>
    ForkingPickler(file, protocol).dump(obj)
BrokenPipeError: [Errno 32] Broken pipe
    nnClassCount, trMaxEpoch, PATH, 'frt', checkpoint = None, cfg = cfg)
  File "C:\Users\Esteban\Desktop\CS224N\CheXpertxEJ\materials.py", line 112, in train
    lossv1, lossv_each = CheXpertTrainer.epochVal(model, dataLoaderVal, optimizer, trMaxEpoch, nnClassCount, loss)
  File "C:\Users\Esteban\Desktop\CS224N\CheXpertxEJ\materials.py", line 185, in epochVal
    for i, (varInput, target) in enumerate(dataLoaderVal):
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\site-packages\torch\utils\data\dataloader.py", line 279, in __iter__
    return _MultiProcessingDataLoaderIter(self)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\site-packages\torch\utils\data\dataloader.py", line 719, in __init__
    w.start()
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\process.py", line 105, in start
    self._popen = self._Popen(self)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\context.py", line 223, in _Popen
    return _default_context.get_context().Process._Popen(process_obj)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\context.py", line 322, in _Popen
    return Popen(process_obj)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\popen_spawn_win32.py", line 33, in __init__
    prep_data = spawn.get_preparation_data(process_obj._name)
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\spawn.py", line 143, in get_preparation_data
    _check_not_importing_main()
  File "C:\Users\Esteban\anaconda3\envs\Chexpert\lib\multiprocessing\spawn.py", line 136, in _check_not_importing_main
    is not going to be frozen to produce an executable.''')
RuntimeError:
        An attempt has been made to start a new process before the
        current process has finished its bootstrapping phase.

        This probably means that you are not using fork to start your
        child processes and you have forgotten to use the proper idiom
        in the main module:

            if __name__ == '__main__':
                freeze_support()
                ...

        The "freeze_support()" line can be omitted if the program
        is not going to be frozen to produce an executable.