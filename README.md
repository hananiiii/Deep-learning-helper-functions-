### ✅ `ImageFolderCustom`
A custom PyTorch `Dataset` class that mimics `torchvision.datasets.ImageFolder`, allowing you to:
- Load datasets organized by folders
- Automatically map class names to indices
- Apply transforms using `torchvision.transforms`

### ✅ `find_classes()`
A helper function to:
- Automatically detect class folders
- Return both a list of class names and a dictionary of `{class_name: index}`

### ✅ `display_random_images()`
A visualization utility that:
- Displays random images from a dataset
- Optionally shows the class label and image shape
- Useful for inspecting samples during training/testing