* Redux:
  * Redux refactor for search state
  * Implement isBusy for checkout
  * Write isBusy handlers in one function
* Avoid re-rendering in ProductDetails map function - try to fetch specified one
* fetchSubdivisions - handle it
* React Hook Form - refactor - make the inputs separate components

## **Consider strange behavior of onClick function**

`{isSearchActive 
          ? <button 
              className='absolute px-2 right-5' 
              onClick={console.log('clear input')}
            >
              <XIcon className="block h-6 w-6" aria-hidden="true" />
            </button> 
          : null} `