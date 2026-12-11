# mesh_rs

**mesh_rs** is a Rust library and command-line tool for analysing 3D-print models: volume, size, triangle count, scaling and basic mesh repair. It is published on [crates.io](https://crates.io/crates/mesh_rs) and powers [slicer_rs](https://github.com/VinukaThejana/slicer_rs), a gRPC service that turns a model's volume into a print cost estimate.

## Features

- **Format Detection**: Automatically detects file formats based on content or extension.
- **Geometric Analysis**:
  - **Diagonal**: Calculate the bounding box diagonal to understand the scale of the object.
  - **Volume**: Compute the mesh's volume with the divergence theorem (the sum of signed tetrahedron volumes). The mesh must be closed for the result to be meaningful.
  - **Triangle Count**: Quickly get the total number of faces in the model.
  - **Comprehensive Stats**: View all metrics (volume, diagonal, triangle count) in a single summary.
- **Mesh Manipulation**:
  - **Scaling**: Uniformly scale meshes to a specific target diagonal length. Useful for normalizing object sizes for printing.
  - **Welding**: Duplicate vertices are merged on load, so STL triangle soup becomes an indexed mesh.
- **Mesh Repair** (library API, in `mesh_rs::repair`):
  - `remove_degenerate_faces`: drops zero-area faces.
  - `remove_duplicate_faces`: drops faces that share the same vertices.
  - `resolve_non_manifold_edges`: splits edges shared by more than two faces, giving the extra faces their own copies of the vertices.
- **Topology warnings**: `stats` reports open or non-manifold edges, so you know when a volume can't be trusted.

## Accuracy and performance

- **Kahan summation**: Volume sums use compensated (Kahan) summation in `f64`, so rounding error stays small on meshes with millions of faces.
- **Parallelism**: Meshes with 1,000+ faces are split into chunks and summed in parallel with [Rayon](https://github.com/rayon-rs/rayon). Bounds and scaling are also parallel.
- **Benchmark**: Volume on a 1.9M-face mesh ran 2.83× faster with 12 threads than single-threaded.

## Supported Formats

Currently, `mesh_rs` supports the following 3D file formats:

- **STL** (Stereolithography) - Binary and ASCII
- **OBJ** (Wavefront)

## Installation

Ensure you have Rust and Cargo installed on your system.

```bash
# Clone the repository
git clone git@github.com:VinukaThejana/mesh_rs.git 

# Navigate to the project directory
cd mesh_rs

# Build the project
cargo build --release

# (Optional) Install globally
cargo install --path .
```

## Usage

The general syntax is:
```bash
mesh_rs <INPUT_FILE> <COMMAND> [ARGS]
```

### Commands

#### 1. Get Mesh Statistics
View comprehensive details including file format, triangle count, diagonal size, and volume.

```bash
mesh_rs model.stl stats
```

#### 2. Calculate Volume
Get the volume of the mesh in cubic units (usually mm³).

```bash
mesh_rs model.obj volume
```

#### 3. Get Bounding Box Diagonal
Measure the diagonal length of the mesh's bounding box.

```bash
mesh_rs input.stl diagonal
```

#### 4. Count Triangles
Get the total number of triangular faces.

```bash
mesh_rs input.obj triangles
```

#### 5. Scale a Mesh
Resize a mesh so its bounding box diagonal matches a specific length.

```bash
# Scale 'input.stl' to have a diagonal of 100 units
mesh_rs input.stl scale 100

# Scale and save to a specific output file
mesh_rs input.obj scale 150 --output scaled_model.obj
```

## Roadmap & Future Goals

We aim to make `mesh_rs` the go-to CLI for 3D model analysis. Future plans include:

- [ ] **More Formats**: Support for PLY, 3MF, and FBX.
- [x] **Mesh Repair**: Degenerate faces, duplicate faces and non-manifold edges.
- [ ] **Hole Filling**: Close open boundaries so volume works on non-watertight meshes.
- [ ] **Slicing Preview**: Generate simple cross-section previews in the terminal.
- [ ] **Batch Processing**: Analyze or convert multiple files in a directory at once.
- [ ] **Metadata Inspection**: Read and display metadata from supported formats.

## License

[MIT License](LICENSE)
