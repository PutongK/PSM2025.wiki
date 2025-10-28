# 🧩 Building PSM2025 in a Conda Environment (with tmux)

## 1. Run the process in a tmux session

If you want to keep your compilation process running in the background, use **tmux**.  
You can check this [tmux introduction page](https://www.redhat.com/en/blog/introduction-tmux-linux) for details.

<pre>
# Start or attach a tmux session
tmux new -s <your_tmux_session_name>
# or
tmux attach -t <your_tmux_session_name>
</pre>

---

## 2. Create and activate a Conda environment

Inside your tmux session, create a clean environment for building the project:

<pre>
# Deactivate any existing environment
conda deactivate

# Create a new build environment
conda create -n &lt;your_env_name&gt; -y -c conda-forge \
  python=3.8 cmake ninja git patch \
  gcc_linux-64 gxx_linux-64 \
  vtk tbb tbb-devel

# Activate it
conda activate &lt;your_env_name&gt;
</pre>

> 💡 **Tip:**  
> Set `CMAKE_PREFIX_PATH` to help CMake locate packages installed via Conda.

<pre>
export CMAKE_PREFIX_PATH="$CONDA_PREFIX"
</pre>

---

## 3. Fix case-sensitive folder name for HLBFGS

There is a small issue with the original repository that can cause CMake errors due to folder name capitalization.

<pre>
# Case-sensitive rename required
cd ~/PSM2025/external
mv HLBFGS hlbfgs
</pre>

---

## 4. Configure and build with Ninja

Use **Ninja** as the build system.  
Check your paths carefully to ensure CMake finds all dependencies.

<pre>
cd ~/PSM2025
mkdir build_cmake && cd build_cmake

cmake .. -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER="$CONDA_PREFIX/bin/x86_64-conda-linux-gnu-cc" \
  -DCMAKE_CXX_COMPILER="$CONDA_PREFIX/bin/x86_64-conda-linux-gnu-c++" \
  -DCMAKE_PREFIX_PATH="$CONDA_PREFIX;$CONDA_PREFIX/lib/cmake" \
  -DVTK_DIR="$CONDA_PREFIX/lib/cmake/$(ls "$CONDA_PREFIX/lib/cmake" | grep -E '^vtk-9\.' | head -n1)" \
  -DTBB_DIR="$CONDA_PREFIX/lib/cmake/TBB"
</pre>

---

## 5. Optional: Install additional libraries

Some builds may require **GSL** (GNU Scientific Library):

<pre>
conda install -y -c conda-forge gsl
</pre>

---

## 6. Compile using Ninja

<pre>
ninja -j"$(nproc)"
</pre>

---

✅ **Summary**

| Step | Description |
|------|--------------|
| 1 | Start a `tmux` session |
| 2 | Create and activate the Conda environment |
| 3 | Fix folder naming for `hlbfgs` |
| 4 | Configure the build with `cmake` and `ninja` |
| 5 | (Optional) Install extra libraries |
| 6 | Run the parallel build |
