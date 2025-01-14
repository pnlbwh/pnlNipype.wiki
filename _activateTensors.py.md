It is very hard to satisfy [luigi-pnlpipe](https://github.com/pnlbwh/luigi-pnlpipe), [pnlNipype](https://github.com/pnlbwh/pnlNipype), and [whitematteranalysis](https://github.com/SlicerDMRI/whitematteranalysis) requirements in one Python environment. Hence, we recommend installing whitematteranalysis in a separate environment so that it can install its preferred `numpy` and `vtk` versions. The [wmql.py](https://github.com/pnlbwh/pnlNipype/blob/master/scripts/wmql.py) script uses [activateTensors.py](https://github.com/pnlbwh/pnlNipype/blob/master/scripts/activateTensors.py) that requires whitematteranalysis environment. To facilitate that, we recommend creating `_activateTensors.py`:

```bash
#!/bin/bash

PREFIX=${NEW_SOFT_DIR}/miniconda3/envs/wma/
${PREFIX}/bin/python ${NEW_SOFT_DIR}/pnlNipype/scripts/activateTensors.py $@
```

and saving it in a shared `bin/` directory. Then, the `bin/` directory must be exported to `PATH`:

> export PATH=/path/to/shared/bin/:$PATH

Now you can run `wmql.py`.
