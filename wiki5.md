		else if(t[0] == 21 && t[1] == 1){
			console.log("event device token");
			var token = "";

			for(var j = 5; j<= t.length-1; j++){
				token += String.fromCharCode(t[j]);
			}

			console.log(token);			
		}
		else if(t[0] == 22 && t[1] == 1){
			console.log("event emulator check");
			//hahahahaha, check whether we use selium or other
			console.log("whether window contains webdriver emit spawn and so on");
		}
		else{
			console.log("event unknown");

			console.log(t);
		}

	}
}