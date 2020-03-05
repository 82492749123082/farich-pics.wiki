**Welcome to the farich-pics wiki!**
_____
# ROOT-file format

## info-sim
* **info_gen**      --- Farich Generator info         
* **events**        --- number of events              
* **momentum**      --- momentum of particles (MeV/c) 
* **theta**         --- polar angle of particles (rad)
* **phi**           --- azimuthal angle of particles  (rad)
* **zDis**          ---                
* **info_rad**      --- Farich Radiator info     
* **layers**        --- vector of layers         
* **layers.first**  --- layers indeces of refraction
* **layers.second** --- layers thickness (mm)       
* **info_pmt**      --- Farich PMT info             
* **name**          --- PMT name                 
* **num_side_x**    ---                  
* **num_side_y**    ---                  
* **gap**           ---                  
* **size**          --- board size, mm   
* **chip_num_size** --- array size (num x num array) 
* **chip_pitch**    --- distance between adjacent pixels 
* **chip_size**     --- pixel size, mm                
* **chip_offset**   --- chip offset                
* **focal_length**  --- distance between Cherenkov radiator and PD&Electrocics
* **trg_window**    ---                 
* **origin_pos._2** --- x coordinate of particles           
* **origin_pos._1** --- y coordinate of particles           
* **origin_pos._0** --- z coordinate of particles   

***

## raw_data
* **id_event**             --- event identifier
* **id_primary**           --- PDG code of the initial particle 
* **pos_primary**          --- 
* **pos_primary._[0-2]**   ---
* **dir_primary**          ---
* **dir_primary._[0-2]**   ---
* **hits**                 ---
* **hits.id_pmt**          ---
* **hits.id_chip**         ---
* **hits.id_layer**        ---
* **hits.id_track**        ---
* **hits.id_track_parent** ---
* **hits.id_hit**          --- 
* **hits.id_fit**          ---
* **hits.wavelength**      --- wavelength of detected photon
* **hits.time**            ---
* **hits.pos_exact._[0-2]**    --- 
* **hits.pos_chip._[0-2]** --- real coordinates of photons on the detector (mm)
* **hits.pos_vertex._[0-2]**   ---
* **hits.dir_vertex._[0-2]**   ---
* **hits.theta.first**     ---
* **hits.theta.second**    ---
* **hits.phi.first**       ---
* **hits.phi.second**      ---
		                 
		                 
		                 
		                 
		                 