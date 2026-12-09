# Please add right gencode for older CUDA/GPU: -gencode arch=compute_35,code=sm_35 -gencode arch=compute_52,code=sm_52 -gencode arch=compute_60,code=sm_60
#
# RTX 4090        = Ada Lovelace    -> compute_89 / sm_89
# RTX 5070 Ti      = Blackwell (GB203) -> compute_120 / sm_120
#   sm_120 codegen requires CUDA Toolkit 12.8 or newer (nvcc --version to check).
#   On an older toolkit, drop the compute_120 line and the binary will still run
#   on the 5070 Ti via PTX JIT from the compute_89 line, but noticeably slower
#   and without Blackwell-specific scheduling.

bitcracker_cuda:
	nvcc -gencode arch=compute_120,code=sm_120 -gencode arch=compute_89,code=sm_89 -gencode arch=compute_80,code=sm_80 -Xptxas -v -o bitcracker_cuda main.cu cuda_attack.cu utils.cu w_blocks.cu

clean:
	rm -rf *.o
	rm -rf ../build/bitcracker_cuda
