# NFT-Reveal-Base-URI-Switch-
NFT Reveal (Base URI Switch)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";

contract RevealNFT is ERC721URIStorage {
    uint256 public nextId;
    string public hiddenURI;
    string public baseURI;
    bool public revealed;

    constructor(string memory _hidden) ERC721("RevealNFT", "RVL") {
        hiddenURI = _hidden;
    }

    function mint() public {
        _mint(msg.sender, nextId);
        _setTokenURI(nextId, hiddenURI);
        nextId++;
    }

    function reveal(string memory _base) public {
        baseURI = _base;
        revealed = true;
    }
}
