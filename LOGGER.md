## For logging in your poly.

Once you have completed the poly.wait_for_config() method in your Poly you can now use:  
`poly.LOGGER.info('This variable is set to %s', variable)`  
`poly.LOGGER.error('This variable is set to %s', variable)`  
`poly.LOGGER.debug('This variable is set to %s', variable)`

### From your SimpleNodeServer:  
`self.LOGGER = self.poly.LOGGER`  
`self.LOGGER.info('This variable is set to %s', variable)`  

### From your Node:  
`self.LOGGER = self.parent.poly.LOGGER`  
`self.LOGGER.info('This variable is set to %s', variable)`  
