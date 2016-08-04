function debsi4(l1, l2, l3, l4){
	var l = debsi2(l1, l2);
	var m = debsi2(l3, l4);
	return l*65536 + m;
}

function translate(dC){
	for(var i =0 ;i<= dC.length-1; i++){
		var t = dC[i];

		if(t[0] == 4 && t[1] == 1){
			console.log("event mouse move");

			if(t[4] != 0){
				var id = "";

				for(var j = 13; j<= t.length-1; j++){
					id += String.fromCharCode(t[j]);
				}

				console.log("target id %s",id);			
			}
			else{
				console.log("target id is empty");
			}

			var clientX = debsi2(t[5], t[6]);
			var clientY = debsi2(t[7], t[8]);

			console.log("clientX %d, clientY %d", clientX, clientY);

			var duration = debsi4(t[9], t[10], t[11], t[12]);
			console.log("duration %d", duration);
		}