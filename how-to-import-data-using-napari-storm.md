# Overview
There are 4 ways to import data when using napari-storm: 

1) Import File Dialog / Drag and Drop -> for known filetypes 
2) Merge with additonal file -> to merge datasets belonging together in different files (known filetype)
3) File Recognition Import -> Experimental way import data, extracts headers from hdf5, csv or npy files and let's you assign 
4) Custom Import -> Use your own python data import script 

![grafik](https://user-images.githubusercontent.com/84520765/187868053-15fc3feb-9ae8-40ee-afae-0eb717e0cee1.png)

# 1) Import File Dialog / Drag and Drop

When you're using a typical SMLM file format, this is your way to go. Simply drag the file over your running napari window and napari-storm will take care of the rest. Currently supported are files from Thunderstorm csv ([[https://zitmen.github.io/thunderstorm/]]), Picasso hdf5 ([[https://github.com/jungmannlab/picasso]]), Abberior Instruments Minflux npy and json files, and of course the napari-storm ns file format  - and more will fowllow. 

# 2) Merge with additional file 

Basically a special case of 1) when you have a multicolor dataset saved in separate files.

# 3) File Recognition Import

This is quite experimental currently and will only work for .csv, .hdf5 and .npy files. It will try to find headers in the file you choose, ask you with a dialog what kind of data you're trying to open and again show you dialogs to assign the headers to the data attribute. 

# 4) Custom Import 
This will allow you to use your own python data import script, but of course you'll first need to paste it into napari-storm. For this simply find the already prepared Custom_Import.py under napari-storm/src/napari_storm/Custom_Import.py.

Next replace everything inside the custom_import_function with your code, which will import the data from the file saved under the filepath, stored in the variable filepath (this is provided by a dialog earlier) or however you want to open the file. To import this into napari-storm you'll need to provide the data in specific array called a numpy recarray and choose da dataset class to which your data fits best. For further information on the dataset classes refer to [[napari-storm dataset classes]]. Anyways, it's best to look at an example:

Let's say you already load a file and extracted the data and put in into the following variables 

       x_pos_nm 
       y_pos_nm
       z_pos_nm

which are lists/numpy arrays of type float with the same lenght. Now you want to create the described numpy recarray, all you need to do for that is 

      data_rec_array = np.rec.array([x, y, z], dtype=lm_base_data_dtype)
where lm_base_data_dtype is just the datatype to tell napari-storm that your input x was actually the x coordinates, y the y coordinates, ... 
In this simple case, having only the 3D coordinates of a number of points you would choose the LocalizationDataBaseClass dataset class. 
This is what you want to return to napari-storm at the end of the custom import function. In the simplest case all you need to provide is the name of the dataset you are trying to import as a string and if the z coordinates are present as a bool and of course the numpy recarray. Putting it all together while simultaneously returning it napari-storm looks like this: 

     name = "my dataset"
     zdim = True
     return LocalizationDataBaseClass(data=data_rec_array, name=name, zdim_present=zdim)

A summary of this tutorial can also be found in the Custom_Import.py file. 
