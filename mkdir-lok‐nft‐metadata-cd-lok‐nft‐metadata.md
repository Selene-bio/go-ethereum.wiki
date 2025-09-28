Welcome to the go-ethereum wiki!
const { ethers } = require("ethers");
const fetch = require("node-fetch");

// Ethereum provider (Infura example)
const provider = new ethers.JsonRpcProvider("https://mainnet.infura.io/v3/YOUR_INFURA_PROJECT_ID");

// League of Kingdoms Land NFT contract address and minimal ABI
const nftAddress = "0x61e90a50137e1f645c9ef4a0d3a4f01477738406";
const abi = [
  "function tokenURI(uint256 tokenId) view returns (string)"
];

const nftContract = new ethers.Contract(nftAddress, abi, provider);

async function fetchMetadata(tokenId) {
  try {
    // Get the tokenURI from the contract
    const tokenURI = await nftContract.tokenURI(tokenId);

    // Convert IPFS URI to HTTP if needed
    let metadataURL = tokenURI;
    if (tokenURI.startsWith("ipfs://")) {
      metadataURL = tokenURI.replace("ipfs://", "https://ipfs.io/ipfs/");
    }

    // Fetch the metadata JSON
    const response = await fetch(metadataURL); 
    const metadata = await response.json();

    // Display the metadata
    console.log("Metadata for token", tokenId, ":", metadata);
  } catch (error) {
    console.error("Error fetching metadata:", error);
  }
}

// Fetch metadata for your token
fetchMetadata(140619);