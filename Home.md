Welcome to the Sample-Repo wiki!
 MCPaymentRequest *request=[[MCPaymentRequest alloc]init];
        
    request.supportedNetworks = supportedNetworks;
        
    request.merchantCapabilities = MCMerchantCapability3DS;
        
    request.requiredShippingAddressFields= MCAddressFieldAll ;
    
    request.requiredBillingAddressFields = MCAddressFieldAll;
        
    request.requiredShippingAddressFields = MCAddressFieldAll;
        
    request.shippingMethods = [self createShippingMethods];
    
    request.paymentSummaryItems = [self createSummaryItemsForShippingMethod:request.shippingMethods.firstObject];
        
    request.shippingType = MCShippingTypeDelivery;