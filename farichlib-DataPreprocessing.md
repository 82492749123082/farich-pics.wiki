### `class farichlib.DataPreprocessing.DataPreprocessing`

This class translates raw data into prepared datasets

#### `DataPreprocessing.get_axis_size(x_center, x_size, pmt_size, gap, chip_size, chip_num_size)`

Returns pixels of the detector

**Parameters**:

* `x_center`: center point of the detector on x side (mm)
* `x_size`: number of PMT on x side
* `pmt_size`: size of one PMT (mm)
* `gap`: distance between adjacent PMTs (mm)
* `chip_size`: size of one pixel in PMT (mm)
* `chip_num_size`: number of pixels in PMT on x side

**Returns**: array from min to max coordinate of the detector with binning as pixels on one side

#### `DataPreprocessing.parse_root(*rootFiles)`

Parse root files

**Parameters**:

* `rootFiles`: paths to ROOT-files

**Returns**: None

#### `DataPreprocessing.parse_pickle(*pickleFiles)`

Parse pickle files

**Parameters**:

* `pickleFiles`: paths to pickle files

**Returns**: None

#### `DataPreprocessing.get_images()`

Return prepared dataset from previously parsed files

**Returns**: (X, y) dataset. X is the pixel detector, y is a vector of coordinate the circle center and its radius (in pixels)

#### `DataPreprocessing.save_data(filename="data/temp.pkl")`

Save prepared dataset to pickle file

**Parameters**:

* `filename`: paths to output file

**Returns**: None