## HelloWorld...

#
>

````
	public static void home() {
		
		for (int i=0; i<=N; i++) {
			
			dis[i] = Integer.MAX_VALUE;
			visited[i] = false;
		}
		
		
		dis[0] = 0;
		
		for (int i=0; i<=N; i++) {
			
			int min = Integer.MAX_VALUE;
			int next = 0;
			
			for (int j=0; j<=N; j++) {
				
				if(!visited[j] && min>dis[j]) {
					
					min = dis[j];
					next = j;
					
				}
			}

		if(min==Integer.MAX_VALUE)	break;
		
		visited[next] = true;
		
		for (int j=0; j<=N; j++) {
			
			if(dis[j] > dis[next] + farm[next][j] && farm[next][j]>0) {
				
				dis[j] = dis[next] + farm[next][j];
			}
		 }
      }
	}
````