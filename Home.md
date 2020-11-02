Welcome to the sparse_training wiki!

### Setting up developement environment
- Download `libxsmm` from [github repository](https://github.com/hfp/libxsmm)
- Install `libxsmm` to your local machine - [instructions](https://github.com/hfp/libxsmm#classic-library-abi)
- Everything related to sparse_training is located in `samples/deeplearning/sparse_training`
    - Once `libxsmm` is properly installed install `pcl_mlp` python package
      - To verify `libxsmm` installation, you can go ahead and try running other sample codes (e.g., `samples/deeplearning/sparse_weight_mult`)
    - `pcl_mlp` is the python-pytorch package that contains `nn.Linear` implementation which utilized `libxsmm` kernels
      - Export environment variable `LIBXSMM_ROOT` to `libxsmm` path
      - Use `python setup.py install` command to install
    - `dlrm` is the recommender model that contains MLP implementation which uses `nn.Linear` layers 
- Once `pcl_mlp` is properly installed, run sample test code
  - `python test_mlp.py`