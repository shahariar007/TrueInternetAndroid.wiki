> new TrueNetwork(this).detect("YOUR_SERVER_IP", new NetworkResult() {
            @Override
            public void result(boolean status) {
                // do what you want based on status 
            }
        });

Just call and get result status false or true. Make sure that true for the internet connection is on and false to connection failed or your server down.