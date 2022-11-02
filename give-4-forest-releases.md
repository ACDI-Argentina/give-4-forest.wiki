# Releases

En esta sección de se listan las especificaciones de las versiones liberada. Las versiones son nonmbradas siguiendo la nomenclatura de [Semantic Versioning](https://semver.org/)

## v1.3.1

### Smart contracts Mainnet

```
PS C:\dev\acdi\project\give-4-forest-contract> $env:BUIDLER_NETWORK="rskMainnet"
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAO_CONTRACT_ADDRESS="0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:ARRAY_LIB_ADDRESS="0x42224e9A29fcdc08cEeeA9bf168b20e5E7508DB3"
PS C:\dev\acdi\project\give-4-forest-contract> $env:ENTITY_LIB_ADDRESS="0x10A02375bC381769F960DC94A44c07Fa82a116a4"        
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAC_LIB_ADDRESS="0xf69FdfE2Ca73137760C1840fF54B630b5a255836"
PS C:\dev\acdi\project\give-4-forest-contract> $env:CAMPAIGN_LIB_ADDRESS="0xfa5788816467e2a8c882752275d3e06406525584"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:ACTIVITY_LIB_ADDRESS="0x760694a3f1280D7661E43d519A62D02E14A51b73"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:DONATION_LIB_ADDRESS="0x53ED4A2031CeAFC562eEFDD4D5FD94be3fB2294f"      
PS C:\dev\acdi\project\give-4-forest-contract> node .\scripts\upgrade-v1.3.1.js
Upgrade v1.3.1
 - BUIDLER_NETWORK: rskMainnet
 - DAO_CONTRACT_ADDRESS: 0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70
 - ARRAY_LIB_ADDRESS: 0x42224e9A29fcdc08cEeeA9bf168b20e5E7508DB3   
 - ENTITY_LIB_ADDRESS: 0x10A02375bC381769F960DC94A44c07Fa82a116a4  
 - DAC_LIB_ADDRESS: 0xf69FdfE2Ca73137760C1840fF54B630b5a255836     
 - CAMPAIGN_LIB_ADDRESS: 0xfa5788816467e2a8c882752275d3e06406525584
 - ACTIVITY_LIB_ADDRESS: 0x760694a3f1280D7661E43d519A62D02E14A51b73
 - DONATION_LIB_ADDRESS: 0x53ED4A2031CeAFC562eEFDD4D5FD94be3fB2294f
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
MilestoneLib deploy
 - MilestoneLib address: 0x1fb498aBc9A79776d37BBA9C03751b3b3C37876E
Crowdfunding deploy
 - Crowdfunding Base: 0x850b599089246f3661461c78A9604068a7607c30
 - Upgrade app
   - DAO Address: 0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70
   - Namespace: 0xf1f3eb40f5bc1ad1344716ced8b8a0431d840b5783aea1fd01786bc26f35ac0f
   - App Id: 0x8e3a5a90ba59317972391d471e3bd5c0381e447d021dd00abc484650b2a4079f
   - App Address: 0x850b599089246f3661461c78A9604068a7607c30
PS C:\dev\acdi\project\give-4-forest-contract>
```

### Smart contracts Testnet

```
PS C:\dev\acdi\project\give-4-forest-contract> $env:BUIDLER_NETWORK="rskTestnet"
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAO_CONTRACT_ADDRESS="0x0ECaDc44331509A486123E538A9B54447D109d70"
PS C:\dev\acdi\project\give-4-forest-contract> $env:ARRAY_LIB_ADDRESS="0xCcDc4B8b9d26f50C1f2a5E07903d6a764C059B85"
PS C:\dev\acdi\project\give-4-forest-contract> $env:ENTITY_LIB_ADDRESS="0x86ceE4159C9F3D42f19B5661551Ace433A556208"
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAC_LIB_ADDRESS="0xf5375179e91117009D8030b6acbCAaeEcB69bBa9"
PS C:\dev\acdi\project\give-4-forest-contract> $env:CAMPAIGN_LIB_ADDRESS="0xa465dAC90E4EA2BC72e2B7051E5CCd1B299bB74B"
PS C:\dev\acdi\project\give-4-forest-contract> $env:ACTIVITY_LIB_ADDRESS="0x75F40Ab737d1f2516225713010247Db196965B49"
PS C:\dev\acdi\project\give-4-forest-contract> $env:DONATION_LIB_ADDRESS="0xb0DbD50d28b24c9088c15EeF400Ce19cC6a43BB4"
PS C:\dev\acdi\project\give-4-forest-contract> node .\scripts\upgrade-v1.3.1.js
Upgrade v1.3.1
 - BUIDLER_NETWORK: rskTestnet
 - DAO_CONTRACT_ADDRESS: 0x0ECaDc44331509A486123E538A9B54447D109d70
 - ARRAY_LIB_ADDRESS: 0xCcDc4B8b9d26f50C1f2a5E07903d6a764C059B85   
 - ENTITY_LIB_ADDRESS: 0x86ceE4159C9F3D42f19B5661551Ace433A556208  
 - DAC_LIB_ADDRESS: 0xf5375179e91117009D8030b6acbCAaeEcB69bBa9     
 - CAMPAIGN_LIB_ADDRESS: 0xa465dAC90E4EA2BC72e2B7051E5CCd1B299bB74B
 - ACTIVITY_LIB_ADDRESS: 0x75F40Ab737d1f2516225713010247Db196965B49
 - DONATION_LIB_ADDRESS: 0xb0DbD50d28b24c9088c15EeF400Ce19cC6a43BB4
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
MilestoneLib deploy
 - MilestoneLib address: 0x5621699772D5d3Af30E3FEDFdC11F87209F31511
Crowdfunding deploy
 - Crowdfunding Base: 0xCaC86EB3654E2d5ae19b5BBd169D7A4cf237C5cc
 - Upgrade app
   - DAO Address: 0x0ECaDc44331509A486123E538A9B54447D109d70
   - Namespace: 0xf1f3eb40f5bc1ad1344716ced8b8a0431d840b5783aea1fd01786bc26f35ac0f
   - App Id: 0x8e3a5a90ba59317972391d471e3bd5c0381e447d021dd00abc484650b2a4079f
   - App Address: 0xCaC86EB3654E2d5ae19b5BBd169D7A4cf237C5cc
PS C:\dev\acdi\project\give-4-forest-contract>
```

## v1.3.0 (se acomoda la versión a partir de aquí)

### Smart contracts Mainnet

```
PS C:\dev\acdi\project\give-4-forest-contract> $env:BUIDLER_NETWORK="rskMainnet"
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAO_CONTRACT_ADDRESS="0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:ARRAY_LIB_ADDRESS="0x42224e9A29fcdc08cEeeA9bf168b20e5E7508DB3"
PS C:\dev\acdi\project\give-4-forest-contract> $env:ENTITY_LIB_ADDRESS="0x10A02375bC381769F960DC94A44c07Fa82a116a4"        
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAC_LIB_ADDRESS="0xf69FdfE2Ca73137760C1840fF54B630b5a255836"
PS C:\dev\acdi\project\give-4-forest-contract> $env:CAMPAIGN_LIB_ADDRESS="0xfa5788816467e2a8c882752275d3e06406525584"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:MILESTONE_LIB_ADDRESS="0x6BC88feA61e67D6B2fF9AF8697A980D624764759"     
PS C:\dev\acdi\project\give-4-forest-contract> $env:ACTIVITY_LIB_ADDRESS="0x760694a3f1280D7661E43d519A62D02E14A51b73"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:DONATION_LIB_ADDRESS="0x53ED4A2031CeAFC562eEFDD4D5FD94be3fB2294f"      
PS C:\dev\acdi\project\give-4-forest-contract> node .\scripts\upgrade-v1.3.0.js
Upgrade v1.3.0
 - BUIDLER_NETWORK: rskMainnet
 - DAO_CONTRACT_ADDRESS: 0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70
 - ARRAY_LIB_ADDRESS: 0x42224e9A29fcdc08cEeeA9bf168b20e5E7508DB3
 - ENTITY_LIB_ADDRESS: 0x10A02375bC381769F960DC94A44c07Fa82a116a4
 - DAC_LIB_ADDRESS: 0xf69FdfE2Ca73137760C1840fF54B630b5a255836
 - CAMPAIGN_LIB_ADDRESS: 0xfa5788816467e2a8c882752275d3e06406525584
 - MILESTONE_LIB_ADDRESS: 0x6BC88feA61e67D6B2fF9AF8697A980D624764759
 - ACTIVITY_LIB_ADDRESS: 0x760694a3f1280D7661E43d519A62D02E14A51b73
 - DONATION_LIB_ADDRESS: 0x53ED4A2031CeAFC562eEFDD4D5FD94be3fB2294f
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
Crowdfunding deploy
 - Crowdfunding Base: 0xe675F16Cac81645Cb2468481a274F2F28b3c6e70
 - Upgrade app
   - DAO Address: 0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70
   - Namespace: 0xf1f3eb40f5bc1ad1344716ced8b8a0431d840b5783aea1fd01786bc26f35ac0f
   - App Id: 0x8e3a5a90ba59317972391d471e3bd5c0381e447d021dd00abc484650b2a4079f
   - App Address: 0xe675F16Cac81645Cb2468481a274F2F28b3c6e70
PS C:\dev\acdi\project\give-4-forest-contract>
```

### Smart contracts Testnet

```
PS C:\dev\acdi\project\give-4-forest-contract> $env:BUIDLER_NETWORK="rskTestnet"
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAO_CONTRACT_ADDRESS="0x0ECaDc44331509A486123E538A9B54447D109d70"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:ARRAY_LIB_ADDRESS="0xCcDc4B8b9d26f50C1f2a5E07903d6a764C059B85"
PS C:\dev\acdi\project\give-4-forest-contract> $env:ENTITY_LIB_ADDRESS="0x86ceE4159C9F3D42f19B5661551Ace433A556208"        
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAC_LIB_ADDRESS="0xf5375179e91117009D8030b6acbCAaeEcB69bBa9"
PS C:\dev\acdi\project\give-4-forest-contract> $env:CAMPAIGN_LIB_ADDRESS="0xa465dAC90E4EA2BC72e2B7051E5CCd1B299bB74B"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:MILESTONE_LIB_ADDRESS="0x7e5c377ECDDa00e682638E687Be7fFA8cEDa36aC"     
PS C:\dev\acdi\project\give-4-forest-contract> $env:ACTIVITY_LIB_ADDRESS="0x75F40Ab737d1f2516225713010247Db196965B49"      
PS C:\dev\acdi\project\give-4-forest-contract> $env:DONATION_LIB_ADDRESS="0xb0DbD50d28b24c9088c15EeF400Ce19cC6a43BB4"      
PS C:\dev\acdi\project\give-4-forest-contract> node .\scripts\upgrade-v1.3.0.js
Upgrade v1.3.0
 - BUIDLER_NETWORK: rskTestnet
 - DAO_CONTRACT_ADDRESS: 0x0ECaDc44331509A486123E538A9B54447D109d70 
 - ARRAY_LIB_ADDRESS: 0xCcDc4B8b9d26f50C1f2a5E07903d6a764C059B85    
 - ENTITY_LIB_ADDRESS: 0x86ceE4159C9F3D42f19B5661551Ace433A556208   
 - DAC_LIB_ADDRESS: 0xf5375179e91117009D8030b6acbCAaeEcB69bBa9      
 - CAMPAIGN_LIB_ADDRESS: 0xa465dAC90E4EA2BC72e2B7051E5CCd1B299bB74B 
 - MILESTONE_LIB_ADDRESS: 0x7e5c377ECDDa00e682638E687Be7fFA8cEDa36aC
 - ACTIVITY_LIB_ADDRESS: 0x75F40Ab737d1f2516225713010247Db196965B49 
 - DONATION_LIB_ADDRESS: 0xb0DbD50d28b24c9088c15EeF400Ce19cC6a43BB4 
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
Crowdfunding deploy
 - Crowdfunding Base: 0x08da23214b8E90D6bC8B154f94922D9D62F7901b
 - Upgrade app
   - DAO Address: 0x0ECaDc44331509A486123E538A9B54447D109d70
   - Namespace: 0xf1f3eb40f5bc1ad1344716ced8b8a0431d840b5783aea1fd01786bc26f35ac0f
   - App Id: 0x8e3a5a90ba59317972391d471e3bd5c0381e447d021dd00abc484650b2a4079f
   - App Address: 0x08da23214b8E90D6bC8B154f94922D9D62F7901b
PS C:\dev\acdi\project\give-4-forest-contract>
```

## v2.0.0

### Smart contracts Mainnet

```

Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Try the new cross-platform PowerShell https://aka.ms/pscore6

PS C:\dev\acdi\project\give-4-forest-contract> npm run rsk-mainnet:deploy                                                  

> @acdi/give4forest-contract@1.2.1 rsk-mainnet:deploy C:\dev\acdi\project\give-4-forest-contract
> npm run compile && buidler deploy --network rskMainnet


> @acdi/give4forest-contract@1.2.1 compile C:\dev\acdi\project\give-4-forest-contract
> copy-files-from-to && buidler compile --force

Reading copy instructions from file copy-files-from-to.cjson

Starting copy operation in "default" mode: (overwrite option is on)
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACL.json to artifacts/ACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLHelpers.json to artifacts/ACLHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLSyntaxSugar.json to artifacts/ACLSyntaxSugar.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AppStorage.json to artifacts/AppStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AragonApp.json to artifacts/AragonApp.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Autopetrified.json to artifacts/Autopetrified.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ConversionHelpers.json to artifacts/ConversionHelpers.json   
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EfemConstants.json to artifacts/EfemConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ERC20.json to artifacts/ERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EtherTokenConstant.json to artifacts/EtherTokenConstant.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRegistryConstants.json to artifacts/EVMScriptRegistryConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRunner.json to artifacts/EVMScriptRunner.json       
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACL.json to artifacts/IACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACLOracle.json to artifacts/IACLOracle.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptExecutor.json to artifacts/IEVMScriptExecutor.json 
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptRegistry.json to artifacts/IEVMScriptRegistry.json 
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernel.json to artifacts/IKernel.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernelEvents.json to artifacts/IKernelEvents.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IMoCState.json to artifacts/IMoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Initializable.json to artifacts/Initializable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IRoCState.json to artifacts/IRoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IsContract.json to artifacts/IsContract.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IVaultRecoverable.json to artifacts/IVaultRecoverable.json   
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelAppIds.json to artifacts/KernelAppIds.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelNamespaceConstants.json to artifacts/KernelNamespaceConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Petrifiable.json to artifacts/Petrifiable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ReentrancyGuard.json to artifacts/ReentrancyGuard.json       
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoleConstants.json to artifacts/RoleConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeERC20.json to artifacts/SafeERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeMath.json to artifacts/SafeMath.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/TimeHelpers.json to artifacts/TimeHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Uint256Helpers.json to artifacts/Uint256Helpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/UnstructuredStorage.json to artifacts/UnstructuredStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/VaultRecoverable.json to artifacts/VaultRecoverable.json     
Compiling...


@aragon/os/contracts/acl/IACL.sol:13:5: Warning: Functions in interfaces should be declared external.
    function hasPermission(address who, address where, bytes32 what, bytes how) public view returns (bool);
    ^-----------------------------------------------------------------------------------------------------^



@aragon/os/contracts/evmscript/IEVMScriptRegistry.sol:24:5: Warning: Functions in interfaces should be declared external.
    function getScriptExecutor(bytes script) public view returns (IEVMScriptExecutor);
    ^--------------------------------------------------------------------------------^



@aragon/os/contracts/common/VaultRecoverable.sol:49:34: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
    function allowRecoverability(address token) public view returns (bool) {
                                 ^-----------^



contracts/MilestoneLib.sol:77:9: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
        uint256 _campaignId,
        ^-----------------^



contracts/MilestoneLib.sol:79:9: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
        address _manager,
        ^--------------^



contracts/Crowdfunding.sol:582:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:583:34: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        DacLib.Dac storage dac = _getDac(_id);
                                 ^----------^



contracts/Crowdfunding.sol:612:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:613:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        CampaignLib.Campaign storage campaign = _getCampaign(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:645:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:646:52: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        MilestoneLib.Milestone storage milestone = _getMilestone(_id);
                                                   ^----------------^



contracts/Crowdfunding.sol:677:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        ActivityLib.Activity storage activity = _getActivity(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:704:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        DonationLib.Donation storage donation = _getDonation(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:764:5: Warning: Function state mutability can be restricted to view
    function _getEntity(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:771:5: Warning: Function state mutability can be restricted to view
    function _getDac(uint256 _id) private returns (DacLib.Dac storage) {
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:775:5: Warning: Function state mutability can be restricted to view
    function _getCampaign(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:782:5: Warning: Function state mutability can be restricted to view
    function _getMilestone(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:789:5: Warning: Function state mutability can be restricted to view
    function _getActivity(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:796:5: Warning: Function state mutability can be restricted to view
    function _getDonation(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).


contracts/DonationLib.sol:42:5: Warning: Function state mutability can be restricted to view
    function isTokenEnabled(Data storage self, address _token)
    ^ (Relevant source part starts here and spans across multiple lines).

Compiled 43 contracts successfully
All contracts have already been compiled, skipping compilation.
2022-09-26T22:42:27.913Z
Network: 30 rskMainnet.

Aragon DAO
-------------------------------------
 Deploy Aragon DAO.
   - DAO - Deploy Kernel Base: 0x0799828E84c064A1B2FEe1D7Fba582676e1749fF
   - DAO - Deploy ACL Base: 0xa6fCaF9b228f896f33745a4af92A298b1ebD1F04
   - DAO - Deploy Registry Factory: 0xC1471560b1029b5D68eb8Cd9502f1814e80FcA7c
   - DAO - Deploy Factory: 0x7d756B4613D857f0d7F7Fc648ADB24E120d080aE
 - DAO: 0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70
 - ACL: 0x5a974DDb7A67275Aa7362872a7f2c9Ba702e329C
PS C:\dev\acdi\project\give-4-forest-contract> $env:DAO_CONTRACT_ADDRESS="0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70"      
PS C:\dev\acdi\project\give-4-forest-contract> npm run rsk-mainnet:deploy                                                  

> @acdi/give4forest-contract@1.2.1 rsk-mainnet:deploy C:\dev\acdi\project\give-4-forest-contract
> npm run compile && buidler deploy --network rskMainnet


> @acdi/give4forest-contract@1.2.1 compile C:\dev\acdi\project\give-4-forest-contract
> copy-files-from-to && buidler compile --force

Reading copy instructions from file copy-files-from-to.cjson

Starting copy operation in "default" mode: (overwrite option is on)
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACL.json to artifacts/ACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLHelpers.json to artifacts/ACLHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLSyntaxSugar.json to artifacts/ACLSyntaxSugar.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AppStorage.json to artifacts/AppStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AragonApp.json to artifacts/AragonApp.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Autopetrified.json to artifacts/Autopetrified.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ConversionHelpers.json to artifacts/ConversionHelpers.json   
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EfemConstants.json to artifacts/EfemConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ERC20.json to artifacts/ERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EtherTokenConstant.json to artifacts/EtherTokenConstant.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRegistryConstants.json to artifacts/EVMScriptRegistryConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRunner.json to artifacts/EVMScriptRunner.json       
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACL.json to artifacts/IACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACLOracle.json to artifacts/IACLOracle.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptExecutor.json to artifacts/IEVMScriptExecutor.json 
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptRegistry.json to artifacts/IEVMScriptRegistry.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernel.json to artifacts/IKernel.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernelEvents.json to artifacts/IKernelEvents.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IMoCState.json to artifacts/IMoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Initializable.json to artifacts/Initializable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IRoCState.json to artifacts/IRoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IsContract.json to artifacts/IsContract.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IVaultRecoverable.json to artifacts/IVaultRecoverable.json   
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelAppIds.json to artifacts/KernelAppIds.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelNamespaceConstants.json to artifacts/KernelNamespaceConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Petrifiable.json to artifacts/Petrifiable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ReentrancyGuard.json to artifacts/ReentrancyGuard.json       
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoleConstants.json to artifacts/RoleConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeERC20.json to artifacts/SafeERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeMath.json to artifacts/SafeMath.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/TimeHelpers.json to artifacts/TimeHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Uint256Helpers.json to artifacts/Uint256Helpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/UnstructuredStorage.json to artifacts/UnstructuredStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/VaultRecoverable.json to artifacts/VaultRecoverable.json     
Compiling...


@aragon/os/contracts/acl/IACL.sol:13:5: Warning: Functions in interfaces should be declared external.
    function hasPermission(address who, address where, bytes32 what, bytes how) public view returns (bool);
    ^-----------------------------------------------------------------------------------------------------^



@aragon/os/contracts/evmscript/IEVMScriptRegistry.sol:24:5: Warning: Functions in interfaces should be declared external.  
    function getScriptExecutor(bytes script) public view returns (IEVMScriptExecutor);
    ^--------------------------------------------------------------------------------^



@aragon/os/contracts/common/VaultRecoverable.sol:49:34: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
    function allowRecoverability(address token) public view returns (bool) {
                                 ^-----------^



contracts/MilestoneLib.sol:77:9: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
        uint256 _campaignId,
        ^-----------------^



contracts/MilestoneLib.sol:79:9: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
        address _manager,
        ^--------------^



contracts/Crowdfunding.sol:582:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:583:34: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        DacLib.Dac storage dac = _getDac(_id);
                                 ^----------^



contracts/Crowdfunding.sol:612:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:613:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        CampaignLib.Campaign storage campaign = _getCampaign(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:645:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:646:52: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        MilestoneLib.Milestone storage milestone = _getMilestone(_id);
                                                   ^----------------^



contracts/Crowdfunding.sol:677:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        ActivityLib.Activity storage activity = _getActivity(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:704:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        DonationLib.Donation storage donation = _getDonation(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:764:5: Warning: Function state mutability can be restricted to view
    function _getEntity(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:771:5: Warning: Function state mutability can be restricted to view
    function _getDac(uint256 _id) private returns (DacLib.Dac storage) {
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:775:5: Warning: Function state mutability can be restricted to view
    function _getCampaign(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:782:5: Warning: Function state mutability can be restricted to view
    function _getMilestone(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:789:5: Warning: Function state mutability can be restricted to view
    function _getActivity(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:796:5: Warning: Function state mutability can be restricted to view
    function _getDonation(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/DonationLib.sol:42:5: Warning: Function state mutability can be restricted to view
    function isTokenEnabled(Data storage self, address _token)
    ^ (Relevant source part starts here and spans across multiple lines).

Compiled 43 contracts successfully
All contracts have already been compiled, skipping compilation.
2022-09-26T23:17:27.119Z
Network: 30 rskMainnet.

Aragon DAO
-------------------------------------
 - DAO: 0x4FDaCd7A2E7734298fFf59eA11Df0Cb2B0bf3b70
 - ACL: 0x5a974DDb7A67275Aa7362872a7f2c9Ba702e329C

Admin Contract
-------------------------------------
 Deploy Admin
 - Admin Base: 0x7E60F4141623B5D8d1eAA4812a5081E1AD55bC31
 - Admin: 0x7D64C1532Efa7bd0d1554b4876d01e8c273fA129
 Permisos
 - CREATE_PERMISSIONS_ROLE
   - User: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
 - Admin initialized
   - Admin account: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e

Exchange Rate Provider Contract
-------------------------------------
 - Rif Token: 0x2acc95758f8b5f583470ba265eb685a8f45fc9d5
 - Doc Token: 0xe700691dA7b9851F2F35f8b8182c69c53CcaD9Db
 - MoC State: 0xb9C42EFc8ec54490a37cA91c423F7285Fa01e257
 - RoC State: 0x541F68a796Fe5ae3A381d2Aa5a50b975632e40A6
 Deploy Exchange Rate Provider.
 - Exchange Rate Provider: 0x6ccE02997A1D66a088DC7fdB59E808C40986fD2E

Crowdfunding Contract
-------------------------------------
 Deploy Libraries
  - Array Lib: 0x42224e9A29fcdc08cEeeA9bf168b20e5E7508DB3
  - Entity Lib: 0x10A02375bC381769F960DC94A44c07Fa82a116a4
  - Dac Lib: 0xf69FdfE2Ca73137760C1840fF54B630b5a255836
  - Campaign Lib: 0xfa5788816467e2a8c882752275d3e06406525584
  - Milestone Lib: 0x6BC88feA61e67D6B2fF9AF8697A980D624764759
  - Activity Lib: 0x760694a3f1280D7661E43d519A62D02E14A51b73
  - Donation Lib: 0x53ED4A2031CeAFC562eEFDD4D5FD94be3fB2294f
 Deploy Crowdfunding
  - Crowdfunding Base: 0x69Ac998e5D7ea7568C1Acd7E3357CE8c0DF919a2
  - Crowdfunding: 0x148407B605611238aC531a30Cc8F8BCfbDCCfC18

Vault Contract
-------------------------------------
 Deploy Vault
  - Vault Base: 0x33FfB5EA9Fe8d0379D59dd3CA774ed421FfB3ff1
  - Vault: 0x0D674BE058C0B5a2B25024ec048D297D00c1968b

Permisos
-------------------------------------
 - SET_EXCHANGE_RATE_PROVIDER_ROLE
   - User: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
 - ENABLE_TOKEN_ROLE
   - User: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
 - TRANSFER_ROLE
   - Contract: 0x148407B605611238aC531a30Cc8F8BCfbDCCfC18

Inicialización
-------------------------------------
 - Vault initialized
 - Crowdfunding initialized
PS C:\dev\acdi\project\give-4-forest-contract> 

```

#### Costo

- Saldo inicial: 0.011126995686430468 RBTC
- Saldo final: 0.009389232360675962 RBTC
- Costo: 0.001737763325754506 RBTC



### Smart contracts Testnet

```

PS C:\dev\acdi\project\give-4-forest-contract> $env:DAO_CONTRACT_ADDRESS="0x0ECaDc44331509A486123E538A9B54447D109d70"
PS C:\dev\acdi\project\give-4-forest-contract> $env:ADMIN_CONTRACT_ADDRESS="0x35e08235457394A1C50dF3C1641BD4996F2EBB5F"
PS C:\dev\acdi\project\give-4-forest-contract> $env:EXCHANGE_RATE_PROVIDER_CONTRACT_ADDRESS="0x0BdfeC3D2EC961a9398DCA6BF77E0027e964Fc24"
PS C:\dev\acdi\project\give-4-forest-contract> npm run rsk-testnet:deploy                                              

> @acdi/give4forest-contract@2.0.0 rsk-testnet:deploy C:\dev\acdi\project\give-4-forest-contract
> npm run compile && buidler deploy --network rskTestnet


> @acdi/give4forest-contract@2.0.0 compile C:\dev\acdi\project\give-4-forest-contract
> copy-files-from-to && buidler compile --force

Reading copy instructions from file copy-files-from-to.cjson

Starting copy operation in "default" mode: (overwrite option is on)
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACL.json to artifacts/ACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLHelpers.json to artifacts/ACLHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ACLSyntaxSugar.json to artifacts/ACLSyntaxSugar.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Admin.json to artifacts/Admin.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AppStorage.json to artifacts/AppStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/AragonApp.json to artifacts/AragonApp.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Autopetrified.json to artifacts/Autopetrified.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ConversionHelpers.json to artifacts/ConversionHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/DocTokenMock.json to artifacts/DocTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EfemConstants.json to artifacts/EfemConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ERC20.json to artifacts/ERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EtherTokenConstant.json to artifacts/EtherTokenConstant.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRegistryConstants.json to artifacts/EVMScriptRegistryConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/EVMScriptRunner.json to artifacts/EVMScriptRunner.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ExchangeRateProvider.json to artifacts/ExchangeRateProvider.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACL.json to artifacts/IACL.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IACLOracle.json to artifacts/IACLOracle.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptExecutor.json to artifacts/IEVMScriptExecutor.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IEVMScriptRegistry.json to artifacts/IEVMScriptRegistry.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernel.json to artifacts/IKernel.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IKernelEvents.json to artifacts/IKernelEvents.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IMoCState.json to artifacts/IMoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Initializable.json to artifacts/Initializable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IRoCState.json to artifacts/IRoCState.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IsContract.json to artifacts/IsContract.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/IVaultRecoverable.json to artifacts/IVaultRecoverable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelAppIds.json to artifacts/KernelAppIds.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/KernelNamespaceConstants.json to artifacts/KernelNamespaceConstants.json      
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/MoCStateMock.json to artifacts/MoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Petrifiable.json to artifacts/Petrifiable.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/ReentrancyGuard.json to artifacts/ReentrancyGuard.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RifTokenMock.json to artifacts/RifTokenMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoCStateMock.json to artifacts/RoCStateMock.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/RoleConstants.json to artifacts/RoleConstants.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeERC20.json to artifacts/SafeERC20.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/SafeMath.json to artifacts/SafeMath.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/TimeHelpers.json to artifacts/TimeHelpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/Uint256Helpers.json to artifacts/Uint256Helpers.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/UnstructuredStorage.json to artifacts/UnstructuredStorage.json
 ✓ Copied [ utf8 ] node_modules/@acdi/efem-contract/artifacts/VaultRecoverable.json to artifacts/VaultRecoverable.json
Compiling...


@aragon/os/contracts/acl/IACL.sol:13:5: Warning: Functions in interfaces should be declared external.
    function hasPermission(address who, address where, bytes32 what, bytes how) public view returns (bool);
    ^-----------------------------------------------------------------------------------------------------^



@aragon/os/contracts/evmscript/IEVMScriptRegistry.sol:24:5: Warning: Functions in interfaces should be declared external.
    function getScriptExecutor(bytes script) public view returns (IEVMScriptExecutor);
    ^--------------------------------------------------------------------------------^



@aragon/os/contracts/common/VaultRecoverable.sol:49:34: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.
    function allowRecoverability(address token) public view returns (bool) {
                                 ^-----------^



contracts/MilestoneLib.sol:77:9: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.       
        uint256 _campaignId,
        ^-----------------^



contracts/MilestoneLib.sol:79:9: Warning: Unused function parameter. Remove or comment out the variable name to silence this warning.       
        address _manager,
        ^--------------^



contracts/Crowdfunding.sol:582:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:583:34: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        DacLib.Dac storage dac = _getDac(_id);
                                 ^----------^



contracts/Crowdfunding.sol:612:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:613:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        CampaignLib.Campaign storage campaign = _getCampaign(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:645:43: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        EntityLib.Entity storage entity = _getEntity(_id);
                                          ^-------------^



contracts/Crowdfunding.sol:646:52: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        MilestoneLib.Milestone storage milestone = _getMilestone(_id);
                                                   ^----------------^



contracts/Crowdfunding.sol:677:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        ActivityLib.Activity storage activity = _getActivity(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:704:49: Warning: Function declared as view, but this expression (potentially) modifies the state and thus requires non-payable (the default) or payable.
        DonationLib.Donation storage donation = _getDonation(_id);
                                                ^---------------^



contracts/Crowdfunding.sol:764:5: Warning: Function state mutability can be restricted to view
    function _getEntity(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:771:5: Warning: Function state mutability can be restricted to view
    function _getDac(uint256 _id) private returns (DacLib.Dac storage) {
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:775:5: Warning: Function state mutability can be restricted to view
    function _getCampaign(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:782:5: Warning: Function state mutability can be restricted to view
    function _getMilestone(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:789:5: Warning: Function state mutability can be restricted to view
    function _getActivity(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/Crowdfunding.sol:796:5: Warning: Function state mutability can be restricted to view
    function _getDonation(uint256 _id)
    ^ (Relevant source part starts here and spans across multiple lines).



contracts/DonationLib.sol:42:5: Warning: Function state mutability can be restricted to view
    function isTokenEnabled(Data storage self, address _token)
    ^ (Relevant source part starts here and spans across multiple lines).

Compiled 43 contracts successfully
All contracts have already been compiled, skipping compilation.
2022-08-11T15:49:59.086Z
Network: 31 rskTestnet.

Aragon DAO
-------------------------------------
 - DAO: 0x0ECaDc44331509A486123E538A9B54447D109d70
 - ACL: 0x8299EC1F9705ED97846769CA81F0dE45eac689eC

Admin Contract
-------------------------------------
 - Admin: 0x35e08235457394A1C50dF3C1641BD4996F2EBB5F

Exchange Rate Provider Contract
-------------------------------------
 - Exchange Rate Provider: 0x0BdfeC3D2EC961a9398DCA6BF77E0027e964Fc24

Crowdfunding Contract
-------------------------------------
 Deploy Libraries
  - Array Lib: 0xCcDc4B8b9d26f50C1f2a5E07903d6a764C059B85
  - Entity Lib: 0x86ceE4159C9F3D42f19B5661551Ace433A556208
  - Dac Lib: 0xf5375179e91117009D8030b6acbCAaeEcB69bBa9
  - Campaign Lib: 0xa465dAC90E4EA2BC72e2B7051E5CCd1B299bB74B
  - Milestone Lib: 0x7e5c377ECDDa00e682638E687Be7fFA8cEDa36aC
  - Activity Lib: 0x75F40Ab737d1f2516225713010247Db196965B49
  - Donation Lib: 0xb0DbD50d28b24c9088c15EeF400Ce19cC6a43BB4
 Deploy Crowdfunding
  - Crowdfunding Base: 0xD05602Df0234AD44e6f15595CeF82F1eb68A27Af
  - Crowdfunding: 0x59C62063dDf860997cE34Ac7AB5f1C01CeF057fD

Vault Contract
-------------------------------------
 Deploy Vault
  - Vault Base: 0xFa87e9018bE029a4E25CD8333438ca2Dc794dBAC
  - Vault: 0x7fF031228371e3dC861c9bBD02995a607A97408c

Permisos
-------------------------------------
 - SET_EXCHANGE_RATE_PROVIDER_ROLE
   - User: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - ENABLE_TOKEN_ROLE
   - User: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
 - TRANSFER_ROLE
   - Contract: 0x59C62063dDf860997cE34Ac7AB5f1C01CeF057fD

Inicialización
-------------------------------------
 - Vault initialized
 - Crowdfunding initialized
PS C:\dev\acdi\project\give-4-forest-contract>

```

## v1.2.0

- @acdi/give4forests-dapp: [1.2.0](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.2.0)
- @acdi/give4forests-feathers: [1.2.0](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.2.0)
- @acdi/give4forests-crowdfunding-contract: [1.2.0](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.2.0)

Upgrade de contratos:

```
PS C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding> $env:BUIDLER_NETWORK="rskMainnet"
PS C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding> $env:CROWDFUNDING_ADDRESS="0xd598F0116dd8c36b4E2aEcF7ac54553E93bD340A"
PS C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding> node .\scripts\upgrade-v1.2.0.js
Upgrade v1.2.0
 - BUIDLER_NETWORK: rskMainnet
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0x7E07dCd98CA3140ae884C711Cec34D3B0545BF51     
   - Dac Lib: 0x3CC26cf808A46d6aCCf11A6d6928193ff6403167        
   - Campaign Lib: 0x2ea6dbb4E6DbC0F87a8CD0B8dC22894fBC96af2A   
   - Milestone Lib: 0xCc7ECF4058255B338640dA6F319EEd0b5d70a0EC  
   - Activity Lib: 0x2Dec5258D6177de8A886AF3DF3ef9f9e12B80222   
   - Donation Lib: 0x7aA170dB95101C902C629aAf77Bd711950508Ec9   
   - Array Lib: 0x71cD4E418d84494dd3430dcB52e0a6156E2C9600      
 - Crowdfunding Base: 0x7587DC1b8673E3689cc4aFdAB9727AeFf099b8b9
 - Upgrade app
   - DAO Address: 0xd598F0116dd8c36b4E2aEcF7ac54553E93bD340A
   - Namespace: 0xf1f3eb40f5bc1ad1344716ced8b8a0431d840b5783aea1fd01786bc26f35ac0f
   - App Id: 0x8e3a5a90ba59317972391d471e3bd5c0381e447d021dd00abc484650b2a4079f   
   - App Address: 0x7587DC1b8673E3689cc4aFdAB9727AeFf099b8b9
```

## v1.1.0

- @acdi/give4forests-dapp: [1.1.0](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.1.0)
- @acdi/give4forests-feathers: [1.1.0](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.1.0)
- @acdi/give4forests-crowdfunding-contract: [1.1.0](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.1.0)

Upgrade de contratos:

```
PS C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding> $env:BUIDLER_NETWORK="rskMainnet"
PS C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding> $env:CROWDFUNDING_ADDRESS="0xfC8bc94Bb3aBc39bed5f5a572CeDe72Df0D498a4"
PS C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding> node .\scripts\upgrade-v1.1.0.js
Upgrade v1.1.0
 - BUIDLER_NETWORK: rskMainnet
 - CROWDFUNDING_ADDRESS: 0xfC8bc94Bb3aBc39bed5f5a572CeDe72Df0D498a4
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
 - ERC20 Tokens
   - RifToken: 0x2acc95758f8b5f583470ba265eb685a8f45fc9d5
   - DocToken: 0xe700691dA7b9851F2F35f8b8182c69c53CcaD9Db
 - RBTC Exchange Rate
   - MoCState: 0xb9C42EFc8ec54490a37cA91c423F7285Fa01e257
   - RoCState: 0x541F68a796Fe5ae3A381d2Aa5a50b975632e40A6
   - ExchangeRateProvider: 0xdC5adcbe3380Db44Bf5A4E5100a90930e112AC47
   - Set ExchangeRateProvider en Crowdfunding
 - Enable token donations
   - RifToken: 0x2acc95758f8b5f583470ba265eb685a8f45fc9d5
   - DocToken: 0xe700691dA7b9851F2F35f8b8182c69c53CcaD9Db
```

## v1.0.0

- @acdi/give4forests-dapp: [v1.0.0](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.0.0)
- @acdi/give4forests-feathers: [v1.0.0](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.0.0)
- @acdi/give4forests-crowdfunding-contract: [v1.0.0](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.0.0)

```
All contracts have already been compiled, skipping compilation.
[2021-02-26T23:05:14.329Z] Deploying on rskMainnet...
Aragon DAO deploy
 - Kernel Base: 0x428ea14BEA4f68a7659bc0962B0F77eC23626D27
 - ACL Base: 0x9B2d3436AC6a9D8c19b543CA10c05Da7bF96aEdf
 - DAO: 0xd598F0116dd8c36b4E2aEcF7ac54553E93bD340A
 - ACL: 0x1fE3a70Fec6B6eF8A289eACD964E6A45d6EbFEfD
Crowdfunding deploy
 - Libraries
   - Array Lib: 0x71cD4E418d84494dd3430dcB52e0a6156E2C9600
   - Entity Lib: 0x7E07dCd98CA3140ae884C711Cec34D3B0545BF51
   - Dac Lib: 0x3CC26cf808A46d6aCCf11A6d6928193ff6403167
   - Campaign Lib: 0x2ea6dbb4E6DbC0F87a8CD0B8dC22894fBC96af2A
   - Milestone Lib: 0xCc7ECF4058255B338640dA6F319EEd0b5d70a0EC
   - Activity Lib: 0x2Dec5258D6177de8A886AF3DF3ef9f9e12B80222
   - Donation Lib: 0x7aA170dB95101C902C629aAf77Bd711950508Ec9
 - Crowdfunding Base: 0x511Dd60B15CF2053fACC428A5A056293d97BD793
 - Crowdfunding: 0xfC8bc94Bb3aBc39bed5f5a572CeDe72Df0D498a4
 - Vault Base: 0x2353D8cEb24B68baDcdb832829C8E5eC17735E6E
 - Vault: 0xd2107E1BF903A8ae90dC4ece7025E23c412215d3
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0x9048F048d6b9Bb99Df1ad1121400e05802F9Ce9d
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x81519F8C093959db4A79D8364addad12dD9E853A
       - Account4: 0xD8C94aDaa7FC0cF79D0C86f2b4102Ce48A68B130
       - Account5: 0x921b37BA0E0e23db6521c90f481aA38Fe6b7B4b1
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x81519F8C093959db4A79D8364addad12dD9E853A
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x81519F8C093959db4A79D8364addad12dD9E853A
       - Account4: 0xD8C94aDaa7FC0cF79D0C86f2b4102Ce48A68B130
       - Account5: 0x921b37BA0E0e23db6521c90f481aA38Fe6b7B4b1
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
   - RECIPIENT_ROLE
       - Account3: 0x81519F8C093959db4A79D8364addad12dD9E853A
       - Account4: 0xD8C94aDaa7FC0cF79D0C86f2b4102Ce48A68B130
       - Account5: 0x921b37BA0E0e23db6521c90f481aA38Fe6b7B4b1
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0x9048F048d6b9Bb99Df1ad1121400e05802F9Ce9d
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
   - CREATE_MILESTONE_ROLE
       - Account3: 0x81519F8C093959db4A79D8364addad12dD9E853A
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
       - Account2: 0x9048F048d6b9Bb99Df1ad1121400e05802F9Ce9d
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
   - CREATE_DAC_ROLE
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0x9048F048d6b9Bb99Df1ad1121400e05802F9Ce9d
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
   - CREATE_MILESTONE_ROLE
       - Account3: 0x81519F8C093959db4A79D8364addad12dD9E853A
       - Account1: 0x42378fEad5534DbAFf26E7Fc10d24Cb9C6648b1e
       - Account2: 0x9048F048d6b9Bb99Df1ad1121400e05802F9Ce9d
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x60Fcf72766F805c04B272796EF1B0B7c4D051c46
   - TRANSFER_ROLE
       - Crowdfunding: 0xfC8bc94Bb3aBc39bed5f5a572CeDe72Df0D498a4
 - ETH Exchange Rate
   - MoCState: 0xb9C42EFc8ec54490a37cA91c423F7285Fa01e257
   - ExchangeRateProvider: 0xc989180987c1Fa22cB023Ee084C55B150247aC9E
 - Enable ETH (RBTC)
 - Initialized
```

## v1.2.0-beta.1

```
_> node .\scripts\upgrade-v1.2.0.js
Upgrade v1.2.0
 - BUIDLER_NETWORK: rskTestnet
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0x5A8161bc9724828a5e01BB5620e48Cc342C39616     
   - Dac Lib: 0xA87903C1537482c43b3E76Dc06a6B3A61B170F1e        
   - Campaign Lib: 0xF52909b1c703142eaDf568A2b262982eb16882d4   
   - Milestone Lib: 0xC8Fb1e0e04AB94d6C46c72e60538f42d6525C9aF  
   - Activity Lib: 0x152c8F248254D76947D1585A3Aaa4A4b0515076D   
   - Donation Lib: 0x57B654e72c9ED35dE3DEda574f5C1A682a55C36e   
   - Array Lib: 0xBF39fbFc22C0A00963dB3ED1729732165567FFc1      
 - Crowdfunding Base: 0x9d8471f8a6ACA7Ba335413fA2D76C5083A4b911a
 - Upgrade app
   - DAO Address: 0x4dBD7eCfd0f6b792b4336e46C696C9164f4f75b7
   - Namespace: 0xf1f3eb40f5bc1ad1344716ced8b8a0431d840b5783aea1fd01786bc26f35ac0f
   - App Id: 0x8e3a5a90ba59317972391d471e3bd5c0381e447d021dd00abc484650b2a4079f
   - App Address: 0x9d8471f8a6ACA7Ba335413fA2D76C5083A4b911a
```

## v1.1.0-beta.1

```
_> node .\scripts\upgrade-v1.1.0.js
Upgrade v1.1.0
 - BUIDLER_NETWORK: rskTestnet
 - CROWDFUNDING_ADDRESS: 0xf4876AC9F3B8e1a5fe77C1CDFa230e5ba414464c
Crowdfunding compile
All contracts have already been compiled, skipping compilation.
 - ERC20 Tokens
   - RifToken: 0x19f64674d8a5b4e652319f5e239efd3bc969a1fe
   - DocToken: 0xCB46c0ddc60D18eFEB0E586C17Af6ea36452Dae0
 - RBTC Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - RoCState: 0x496eD67F77D044C8d9471fe86085Ccb5DC4d2f63
   - ExchangeRateProvider: 0xa7A3fb7702FaDE27c98FB6D6ABEEe5C0cdE882bF
   - Set ExchangeRateProvider en Crowdfunding
 - Enable token donations
   - RifToken: 0x19f64674d8a5b4e652319f5e239efd3bc969a1fe
   - DocToken: 0xCB46c0ddc60D18eFEB0E586C17Af6ea36452Dae0
```

## v1.0.0-beta.3

URL: https://beta.give4forest.org

- @acdi/give4forests-dapp: [v1.0.0-beta.3](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.0.0-beta.3)
- @acdi/give4forests-feathers: [v1.0.0-beta.3](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.0.0-beta.3)
- @acdi/give4forests-crowdfunding-contract: [v1.0.0-beta.3](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.0.0-beta.3)

### Deploy 3

```
All contracts have already been compiled, skipping compilation.
[2021-02-25T17:52:41.742Z] Deploying on rskTestnet...
Aragon DAO deploy
 - Kernel Base: 0x954e6d36aD7B610Efb8237f6425D14f32eE7262A
 - ACL Base: 0x99feEa8fBD49456bee268D259aa141784C5dF845
 - DAO: 0x4dBD7eCfd0f6b792b4336e46C696C9164f4f75b7
 - ACL: 0x599e06F85C2b6bE08206F689a35F706def0Bd103
Crowdfunding deploy
 - Libraries
   - Array Lib: 0xBF39fbFc22C0A00963dB3ED1729732165567FFc1
   - Entity Lib: 0x5A8161bc9724828a5e01BB5620e48Cc342C39616
   - Dac Lib: 0xA87903C1537482c43b3E76Dc06a6B3A61B170F1e
   - Campaign Lib: 0xF52909b1c703142eaDf568A2b262982eb16882d4
   - Milestone Lib: 0xC8Fb1e0e04AB94d6C46c72e60538f42d6525C9aF
   - Activity Lib: 0x152c8F248254D76947D1585A3Aaa4A4b0515076D
   - Donation Lib: 0x57B654e72c9ED35dE3DEda574f5C1A682a55C36e
 - Crowdfunding Base: 0x2E6fAE9D4382ED9d2487Fd7AA2938b0b20332275
 - Crowdfunding: 0xf4876AC9F3B8e1a5fe77C1CDFa230e5ba414464c
 - Vault Base: 0x4191D7da12a345Cb5C1Ae7dcd2Bf9439B5e0AbC7
 - Vault: 0xF36AC1f9b45EfA23206e580fD22dc23056933bC0
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
(node:27028) UnhandledPromiseRejectionWarning: TypeError: this.removeListener is not a function
    at Object.receipt (C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding\node_modules\@nomiclabs\truffle-contract\lib\handlers.js:141:10)
    at Function.start (C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding\node_modules\@nomiclabs\truffle-contract\lib\override.js:49:24)
(node:27028) UnhandledPromiseRejectionWarning: Unhandled promise rejection. This error originated either by throwing inside of an async function without a catch block, or by rejecting a promise which was not handled with .catch(). (rejection id: 2658)
(node:27028) [DEP0018] DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0xf4876AC9F3B8e1a5fe77C1CDFa230e5ba414464c
 - ETH Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - ExchangeRateProvider: 0x2a530e9517503362ce62aabF9Df83f5400F7e99c
 - Enable ETH (RBTC)
 - Initialized
```
### Deploy 2

```
All contracts have already been compiled, skipping compilation.
[2021-02-24T12:27:56.752Z] Deploying on rskTestnet...
Aragon DAO deploy
 - Kernel Base: 0x31044aC8Abd61504703E5C66e87a63547FC97c7d
 - ACL Base: 0xFa0740c39260834634cED9cf09F4A9040EA42544
 - DAO: 0xc7C56fdfD7884bdFe75084Af70EE110f790125cf
 - ACL: 0x55386032e5a5D6018962132bb2D9D98718B288E3
Crowdfunding deploy
 - Libraries
   - Array Lib: 0x150691EBB19CC0AC68e753353A824D7c1d9fd59C
   - Entity Lib: 0x1a2353184738346b372113332066afe9B9cE58Ee
   - Dac Lib: 0x26b6Ed190dbC5f8d40dF3C8a55EbB4BA092d3B74
   - Campaign Lib: 0x13B878Eca51a7D409d782a4Ed3cf422794153a35
   - Milestone Lib: 0x9CF9e46662c8E336093d1BDE2aFefDe75B516003
   - Activity Lib: 0xAB7Af8E33F99b8eDA6fAe8e05911b80450258251
   - Donation Lib: 0x7a12713C98d1D7D9aaF313692261712EbF28Ba53
 - Crowdfunding Base: 0x0D52D2141021CDb4Cd938b4bF9533c0a87341d14
 - Crowdfunding: 0x0d6e8a5E84dcb19cDF4eC17829Bc2907e7869f21
 - Vault Base: 0xaf39c56E826dE4E1af277Ea5b6A19c662CEdfb82
 - Vault: 0xFd7f748af4b0b80Cc9c5EC5586172d4979738462
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
(node:20576) UnhandledPromiseRejectionWarning: TypeError: this.removeListener is not a function
    at Object.receipt (C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding\node_modules\@nomiclabs\truffle-contract\lib\handlers.js:141:10)
    at Function.start (C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding\node_modules\@nomiclabs\truffle-contract\lib\override.js:49:24)
    at process._tickCallback (internal/process/next_tick.js:68:7)
(node:20576) UnhandledPromiseRejectionWarning: Unhandled promise rejection. This error originated either by throwing inside of an async function without a catch block, or by rejecting a promise which was not handled with .catch(). (rejection id: 1009)
(node:20576) [DEP0018] DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
(node:20576) UnhandledPromiseRejectionWarning: TypeError: this.removeListener is not a function
    at Object.receipt (C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding\node_modules\@nomiclabs\truffle-contract\lib\handlers.js:141:10)
    at Function.start (C:\dev\acdi\project\efem-aragon-apps\apps\crowdfunding\node_modules\@nomiclabs\truffle-contract\lib\override.js:49:24)
    at process._tickCallback (internal/process/next_tick.js:68:7)
(node:20576) UnhandledPromiseRejectionWarning: Unhandled promise rejection. This error originated either by throwing inside of an async function without a catch block, or by rejecting a promise which was not handled with .catch(). (rejection id: 1442)
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0x0d6e8a5E84dcb19cDF4eC17829Bc2907e7869f21
 - ETH Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - ExchangeRateProvider: 0x80Cfd59462B5dFEd38eaC5d8269E09CF341940AB
 - Enable ETH (RBTC)
 - Initialized
```

### Deploy 1 

```
All contracts have already been compiled, skipping compilation.
[2021-02-21T16:21:40.513Z] Deploying on rskTestnet...
Aragon DAO deploy
 - Kernel Base: 0x5bee5be65121dEd9f9F66eFeA4a30f53c877C983
 - ACL Base: 0x992e2E93e8168f01De6c41903cF0869f48DCe1F4
 - DAO: 0x81Da58ccfB23224d625161aCC448cda315729923
 - ACL: 0xe236318f78668B3D697ACEE1bB7FDe6e8828DB5F
Crowdfunding deploy
 - Libraries
   - Array Lib: 0x35759882Fd91fc86fA214711043ad731fCe3EA1e
   - Entity Lib: 0xd38eC13984Ddd9D2513A4E2403A018dD157B9154
   - Dac Lib: 0xBC181DbAEb37ff9F866f33650e482dfc8488BDB6
   - Campaign Lib: 0x4C483A14070d382951D9a97518eB90841bF96A52
   - Milestone Lib: 0xba384E1245f85Bf7123E5b4Db609AFA2813B5be6
   - Activity Lib: 0x6Ad5d85e570abEB80f65e3DE0A0b109A7e9de184
   - Donation Lib: 0x90199A921Da3dB2136e2503ed6ACfb2A84D886F5
 - Crowdfunding Base: 0x23881475B038A26dB60FB622192Eb1944B31a203
 - Crowdfunding: 0x89B602942b6194427D83754F818a7dA3a20459Dc
 - Vault Base: 0x0B1e8260f0bbb042b6Dc04C953f2390cF7a80602
 - Vault: 0x8DA569c30195BDe1Da7321d210f854ee26FdeE2f
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0x89B602942b6194427D83754F818a7dA3a20459Dc
 - ETH Exchange Rate
   - MoCState: 0x0adb40132cB0ffcEf6ED81c26A1881e214100555
   - ExchangeRateProvider: 0x79cee0644EdEc23191Dd41db2B7020FB83bE2899
 - Enable ETH (RBTC)
 - Initialized
```

## v1.0.0-beta.2

URL: https://beta.give4forest.org

- @acdi/give4forests-dapp: [v1.0.0-beta.2](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.0.0-beta.2)
- @acdi/give4forests-feathers: [v1.0.0-beta.2](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.0.0-beta.2)
- @acdi/give4forests-crowdfunding-contract: [v1.0.0-beta.2](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.0.0-beta.2)

```
All contracts have already been compiled, skipping compilation.
[2021-01-19T20:03:53.563Z] Deploying on rskTestnet...
Aragon deploy
 - Kernel Base: 0x52433a75232330A70b8c618fA2AC73ae96139894
 - ACL Base: 0xbA60caa824473Fbe8E433BB7f819b0f1E931Aab8
 - DAO: 0xaF034c51f7E863A6A932103cE534cAE8683F8b94     
 - ACL: 0x4394A1f447Ccfd30b8246116D54bcE08aB334C28     
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0xC82c3482C733Ef4eF999A6c3Dc80a36EE91B8EdD   
   - Dac Lib: 0x20836F622d086cF62979648F95B3995fda700aB3      
   - Campaign Lib: 0x9e1D177389DcFaBcA52a5Ef964D80cB95f1f18b4 
   - Milestone Lib: 0x75c8DdF43039bAD759ec3f0423458926151A301f
   - Activity Lib: 0x988117D9A25D473f865E38534Cc4489e2F0960e6 
   - Donation Lib: 0x7B47A0F1c379BC2248343269384649a4B64c8924 
   - Array Lib: 0x92A1f8Fc01671B4d3c138Cdb38D48B3435012c06
 - Crowdfunding Base: 0x42F22aCe375C3711919d8F4A9B3791D7794234fA
 - Crowdfunding: 0x589F5CBd598eA7e466662909F49c95a51664B3B0
 - Vault Base: 0xD447bD2c0CC26D02Fdd949eB182915B7Aa8A9A5b
 - Vault: 0x229c149197CF05e8Cf757195ca2BB4C8FF47Ae07
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0x589F5CBd598eA7e466662909F49c95a51664B3B0
 - ETH Exchange Rate
   - ExchangeRateProvider: 0x806e1C60a2d98de8776A3cC62DEfdA6DEd3fEf13
 - Enable ETH (RBTC)
 - Initialized
```

## v1.0.0-beta.1

URL: https://beta.give4forest.org

- @acdi/give4forests-dapp: [v1.0.0-beta.1](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.0.0-beta.1)
- @acdi/give4forests-feathers: [v1.0.0-beta.1](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.0.0-beta.1)
- @acdi/give4forests-crowdfunding-contract: [v1.0.0-beta.1](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.0.0-beta.1)

```
All contracts have already been compiled, skipping compilation.
[2020-11-26T00:16:59.671Z] Deploying on rskTestnet...
Aragon deploy
 - Kernel Base: 0xFabE189A786f172F9523aA758a3AeF3cA1571aE9
 - ACL Base: 0x96B2f1576Db1F82109EE76F9d746a64c306Ad529
 - DAO: 0x90bD67De40647f2BcC42b084C263A3477E5cab74
 - ACL: 0x203640bf6bC083d6F86234f7808a9106EC3C8600
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0x7632D18df86Bc9785dd06B843d589695180Af142
   - Dac Lib: 0x9d6261D2e324967bb5130B10d626A3B080AEafBc
   - Campaign Lib: 0x014215B7b6d6dFE510827E91A4E09E2caa65392a
   - Milestone Lib: 0x326e634AdC71f01A898CD3D5341fd7d88c56cd2c
   - Activity Lib: 0xfeaFEc1B7c42dc713a2289A2626BF389a45ede1B
   - Donation Lib: 0x03a9097612FfD93f1c07F05Ad1c168A930694a7E
   - Array Lib: 0xd7Fa5359f2F913587dC2D9473b89b9B5E6A6CB48
 - Crowdfunding Base: 0x8B5C7bfb31f86bd44b828d37571f95F48Ec55bCe
 - Crowdfunding: 0xD647aA8c594423c45F5A96d29b653f5d961974CA
 - Vault Base: 0x64b2D854A8CB47f230fE066FA7773ac520429290
 - Vault: 0x6eB0B46Cfd8ff25e78908EeaD8e255F20fea912a
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0xD647aA8c594423c45F5A96d29b653f5d961974CA
 - ETH Exchange Rate
   - ExchangeRateProvider: 0x3C8e48cF9d14696E4cB0a4a98c2f87dD3aB6C043
 - Enable ETH (RBTC)
 - Initialized
```

## v1.0.0-alpha.4

- @acdi/give4forests-dapp: [v1.0.0-alpha.4](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.0.0-alpha.4)
- @acdi/give4forests-feathers: [v1.0.0-alpha.4](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.0.0-alpha.4)
- @acdi/give4forests-crowdfunding-contract: [v1.0.0-alpha.5](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.0.0-alpha.5)

```
All contracts have already been compiled, skipping compilation.
[2020-11-26T00:16:59.671Z] Deploying on rskTestnet...
Aragon deploy
 - Kernel Base: 0xFabE189A786f172F9523aA758a3AeF3cA1571aE9
 - ACL Base: 0x96B2f1576Db1F82109EE76F9d746a64c306Ad529
 - DAO: 0x90bD67De40647f2BcC42b084C263A3477E5cab74
 - ACL: 0x203640bf6bC083d6F86234f7808a9106EC3C8600
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0x7632D18df86Bc9785dd06B843d589695180Af142
   - Dac Lib: 0x9d6261D2e324967bb5130B10d626A3B080AEafBc
   - Campaign Lib: 0x014215B7b6d6dFE510827E91A4E09E2caa65392a
   - Milestone Lib: 0x326e634AdC71f01A898CD3D5341fd7d88c56cd2c
   - Activity Lib: 0xfeaFEc1B7c42dc713a2289A2626BF389a45ede1B
   - Donation Lib: 0x03a9097612FfD93f1c07F05Ad1c168A930694a7E
   - Array Lib: 0xd7Fa5359f2F913587dC2D9473b89b9B5E6A6CB48
 - Crowdfunding Base: 0x8B5C7bfb31f86bd44b828d37571f95F48Ec55bCe
 - Crowdfunding: 0xD647aA8c594423c45F5A96d29b653f5d961974CA
 - Vault Base: 0x64b2D854A8CB47f230fE066FA7773ac520429290
 - Vault: 0x6eB0B46Cfd8ff25e78908EeaD8e255F20fea912a
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - EXCHANGE_RATE_ROLE
   - SET_EXCHANGE_RATE_PROVIDER
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0xD647aA8c594423c45F5A96d29b653f5d961974CA
 - ETH Exchange Rate
   - ExchangeRateProvider: 0x3C8e48cF9d14696E4cB0a4a98c2f87dD3aB6C043
 - Enable ETH (RBTC)
 - Initialized
```

## v1.0.0-alpha.3

- @acdi/give4forests-dapp: [v1.0.0-alpha.3](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.0.0-alpha.3)
- @acdi/give4forests-feathers: [v1.0.0-alpha.3](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.0.0-alpha.3)
- @acdi/give4forests-crowdfunding-contract: [v1.0.0-alpha.4](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.0.0-alpha.4)

```
Aragon deploy
 - Kernel Base: 0xCDB3158926Cd29Db11A087EF1C6bc476373d7088
 - ACL Base: 0x93AB3bcEcA922d9732128162C931E456B61c53Af
 - DAO: 0x6F036477a7E42160EC5e3aC5596e4E2ff902461e
 - ACL: 0xF8D4d03bFCB9995d984b96FFb3405b6cE4fDaAb2
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0x9c2E36c2abC397aaAf4B50e56b294cCf1ad477ac
   - Dac Lib: 0xA7B5D3DdE147F9Faa20B25a95C72F95A513398Be
   - Campaign Lib: 0x285511e7eFDB70F6978Da91a88e09eb5b475ceAb
   - Milestone Lib: 0xbe062213E4A9A33C0f51BCCEdB63d7a089755C1C
   - Activity Lib: 0x5D3072DAE6186119E07A7747af8Ed40d36cC99a7
   - Donation Lib: 0xc0C865D33Ec18772ACAb26ea6257308Cda49790D
   - Array Lib: 0x4860eee22Fc1Dc25564499eB15deBdaB9a12537C
 - Crowdfunding Base: 0xe943957C683Ffda33e1b8f436A0f0bDf334B76F5
 - Crowdfunding: 0x1f072b8B9ec6C6E8640E2e40Ec233AEe0ACD4Be6
 - Vault Base: 0xdD221F6712C94A5239BF2AE6F65D7aEB07ad9cfE
 - Vault: 0xDA16EF5aF0ACfA9396d0704452A9260D3CD13dfb
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - EXCHANGE_RATE_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - ENABLE_TOKEN_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0x1f072b8B9ec6C6E8640E2e40Ec233AEe0ACD4Be6
 - ETH Exchange Rate
 - Enable ETH (RBTC)
 - Initialized
```

## v1.0.0-alpha.2

- @acdi/give4forests-dapp: [v1.0.0-alpha.2](https://github.com/ACDI-Argentina/give-4-forest-dapp/releases/tag/1.0.0-alpha.2)
- @acdi/give4forests-feathers: [v1.0.0-alpha.2](https://github.com/ACDI-Argentina/give-4-forest-feathers/releases/tag/1.0.0-alpha.2)
- @acdi/give4forests-crowdfunding-contract: [v1.0.0-alpha.3](https://github.com/ACDI-Argentina/efem-aragon-apps/releases/tag/1.0.0-alpha.3)

```
Aragon deploy
 - Kernel Base: 0x54037FeB4849ff344fF1777b8eDC1542dEF39EAd
 - ACL Base: 0xcbd37b00F16e653BF7E82e29590b91058cdd2219
 - DAO: 0x7FE3cb7D74276205Bf6395181eB8B844C6f129e5     
 - ACL: 0xe33621E2996ED2706C18b06B16292804627C57a3     
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0xf4D814458CB8be9b425E71B73Fea8D9f622209eD     
   - Dac Lib: 0x056cDd3bb0FD133D9De10A648420C01C405184C1        
   - Campaign Lib: 0xEDb7926c4Aa6CA7AbEFfBE875d92C195D07F3c13   
   - Milestone Lib: 0xFA0aF1A710a3c15995DAe25e4CfD707BC9F543c4  
   - Activity Lib: 0xE04512f6707C72Ca82a91F54cB3A0e46B1324093   
   - Budget Lib: 0x708e4E0d5F71aDC04a590c68Eff5e6196aaE4e63     
   - Donation Lib: 0xb4e12016e69b266cf19c788dCF1D3216C6EfdF18   
   - Array Lib: 0x2A03277bBEec2929C4c48e6dAc36551b2eff301c
 - Crowdfunding Base: 0xc630AF29F3f273E9C01223D41781b3594B3530a9
 - Crowdfunding: 0x49733dF856718066Ca3eFA3a55B1Fa00c74C13de
 - Vault Base: 0xAfA9EF788227c97956d95c1612Ba70dFBa7098fB
 - Vault: 0x85BB62b4e4594aB3F946A3C993d699A7Ae79316a
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - EXCHANGE_RATE_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0x49733dF856718066Ca3eFA3a55B1Fa00c74C13de
 - ETH Exchange Rate
 - Initialized
```

El smart contract de Crowdfunding puede explorarse desde [aquí](https://explorer.testnet.rsk.co/address/0x49733df856718066ca3efa3a55b1fa00c74c13de).

Costo de deploy: 0.0016196326 RBTC; 17.69 USD (10.928 USD / RBTC)

> Para el deploy de release se quitó la funcionalidad de *transferencia* porque el smart contract está al límite de tamaño. Este punto debe optimizarse.


## v1.0.0-alpha.1

- @acdi/give4forests-dapp: v1.0.0-alpha.1
- @acdi/give4forests-feathers: v1.0.0-alpha.1
- @acdi/give4forests-crowdfunding-contract: v1.0.0-alpha.1

```
Aragon deploy
 - Kernel Base: 0x2F02F5807359979E40AA96BdDc3D31846Ea23D13
 - ACL Base: 0x133DC18C5235b67092C390311fF60156541754f3
 - DAO: 0x7fb605F8cdA26B8F722d3274dFE39339bf76508e     
 - ACL: 0x5928eDE4a71F183b15886E36E8eb3733375ba629     
Crowdfunding deploy
 - Libraries
   - Entity Lib: 0x527335dA6F71BCbEC28b95f764BbbB359466b963   
   - Dac Lib: 0xA9A9aC35988169bBEeeE0f4316e54D166E486493      
   - Campaign Lib: 0xe86935b33E3915d5DD543C648FafDa7F81375EEB 
   - Milestone Lib: 0x1766E2c5a07d46afd19d59D6928E9A9Eb60970BD
   - Budget Lib: 0x278C8032eac09970EF7614808159C042DE1c4554   
   - Donation Lib: 0x56d22070c050aEB948163bC03a2b0F81af805F89
   - Array Lib: 0x1f1D39e9c187D68ee36D0B21B0B401C78740bF32
 - Crowdfunding Base: 0x11CC09C6c199b057fF74f92D8e6B431B4D40336A
 - Crowdfunding: 0x8baf2C0AFB7c4e8baa9890982669d73307706610
 - Vault Base: 0x79C78F5492AC6c6B1A42e1F6ED24Db8A80fa4469
 - Vault: 0x148e894bBB5ffc901BaBfd98a1FAa729a67c4a84
 - Set groups
   - DELEGATE_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CAMPAIGN_MANAGER_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
   - CAMPAIGN_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - MILESTONE_MANAGER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
   - MILESTONE_REVIEWER_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - RECIPIENT_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account4: 0xd97f0f2b7a96099dB0863B8313D83086d1E01292
       - Account5: 0x768C06E270491c03D86f5fC2B9E1ba9E837067eB
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
 - Set permissions
   - CREATE_DAC_ROLE
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_CAMPAIGN_ROLE
       - Account2: 0xdEC19efEEf1962D82FfAA3FC8C9A8064BF5Bbe3c
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - CREATE_MILESTONE_ROLE
       - Account3: 0x8B5Ea78bfa461b81DFFd032D1e5Ed38b9b62651b
       - Account1: 0x9deC90af27E95299D56Cef85eE1aD7E77353dDBB
   - EXCHANGE_RATE_ROLE
       - Deployer: 0x41ba2e6eF76ABFd57fC0DD03e696c711EC4002Ca
   - TRANSFER_ROLE
       - Crowdfunding: 0x8baf2C0AFB7c4e8baa9890982669d73307706610
 - ETH Exchange Rate
 - Initialized
```

El smart contract de Crowdfunding puede explorarse desde [aquí](https://explorer.testnet.rsk.co/address/0x8baf2c0afb7c4e8baa9890982669d73307706610).

Costo de deploy: 0.0016120962244679 RBTC; 18.82 USD (11.673 USD / RBTC)