Welcome to the garbage wiki!

conda create -n tensorflow_gpuenv tensorflow-gpu

conda activate tensorflow_gpuenv

conda deactivate

python -c "import tensorflow as tf; print(tf.contrib.eager.num_gpus())"