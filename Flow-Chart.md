Welcome to the RapidDTA_FocusingApproach wiki!
flash_DTA. Python DLL.
main_api
input

output.h
utility
geometry

key factor: subarea_significance_flag, true and false
subarea_sig_index internal zone id
traffic analysis is a cluster of zones, is used for statistics only

claim: this is not a super zone concept.



	g_read_input_data(assignment);

	g_ReadDemandFileBasedOnDemandFileList(assignment);
	
	---
	internal steps
	preread demand
	subarea significant flag.
	
	read demand into the reduced OD column, the size of zones has been reduced. 
	
	standard input: node, link
	input: subarea.csv
	original OD demand matrix
	
	output: subarea_related zones for visualization
	network is not changed as it is focusing approach. 
	
	subarea related od matrix. 
	
	
	--
	DTALIte read, subarea related od matrix.

	
	folder structure.
	
	subarea workspace
	subare_related_OD

	main
	input entire network
	input subare_related_OD matrix
	
	node-zone mapping will be reduced, 
	
	3K*3K to 500*500
	
	subarea: 300 inside zones
	200 outside signifacant zones.
	
	500*3K 500 origins, 3K destinations
	
	run normal DTA.
	
	
	subarea is defined through NEXTA.
	
	
	-- step 
	
	g_ReadDemandFileBasedOnDemandFileList
	
	1. bool g_read_subarea_CSV_file(Assignment& assignment)
	2. 		// pre read demand 
		double total_preload_demand = g_pre_read_demand_file(assignment);

	2.1. open settings.csv, fetch all demand files: format: column and matrix
	
	result:
									g_zone_vector[from_zone_seq_no].preread_total_O_demand += demand_value;
									g_zone_vector[from_zone_seq_no].preread_ODdemand[to_zone_seq_no] += demand_value;

	2.2 test if a zone is inside the subarea 
			for (int orig = 0; orig < g_zone_vector.size(); orig++)  // o
						for (int dest = 0; dest < g_zone_vector.size(); dest++) //d

{{

	bool intersect_flag = g_get_line_polygon_intersection(Ax, Ay, Bx, By, assignment.g_subarea_shape_points);  //test if OD pair passes through the subarea

				if (intersect_flag == true)
				{
					if (g_zone_vector[orig].preread_ODdemand.find(dest) != g_zone_vector[orig].preread_ODdemand.end())
					{
						total_related_demand += g_zone_vector[orig].preread_ODdemand[dest];
						origin_zone_impact_volume += g_zone_vector[orig].preread_ODdemand[dest];
						g_zone_vector[orig].subarea_impact_flag[dest] = true;
					}
				}

} for each dest
			g_zone_vector[orig].origin_zone_impact_volume = origin_zone_impact_volume;
			if (origin_zone_impact_volume < 5)
			{
				g_zone_vector[orig].subarea_significance_flag = false;
				non_impact_zone_count++;
				// if there are more than y = 5 vehicles from a zone passing through the subarea(with the mark from step 2), 
				//then we keep them in shortest path computing.
			}

} for each origin

	step 2.4: 		int cutoff_zone_size = max(inside_zone_count*2, max(150, g_zone_vector.size()/20));

		// use the following rule to determine how many zones to keep as origin zones, we still keep all destination zones
			// sort 
			if(origin_zone_volume_vector.size() > 0)
			{
			std::sort(origin_zone_volume_vector.begin(), origin_zone_volume_vector.end());


			// determine the cut off value;
			int cut_off_zone_index = max(0, origin_zone_volume_vector.size() - (cutoff_zone_size - inside_zone_count));

			float volume_cut_off_value = origin_zone_volume_vector[cut_off_zone_index];
			
	step 2.5: decide if an impacted subarea is significantly related to to the subaera, according to the impact OD volume. 
	
	step 2.6: group subarea related zones to traffic analysis districts. 
	
	
	step 3: read OD matrix again 
	
	skipping mechanism
	
								from_zone_seq_no = assignment.g_zoneid_to_zone_seq_no_mapping[o_zone_id];
								int from_zone_sindex = g_zone_vector[from_zone_seq_no].subarea_sig_index;
								if (from_zone_sindex == -1)
								continue;

	consider ODME. link measurement. only consider the links inside the subarea