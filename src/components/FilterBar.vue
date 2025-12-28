<template>
  <section class="lyt-section typ-main-bar">
    <div class="container">
      <div class="bs-filter-box-wrapper">
        <div class="search-box">
          <div class="search-box-wrapper">
            <input type="search" class="search-input" />

            <div class="button-wrapper">
              <div class="clear-icon">
                <span class="icon icon-cross"></span>
              </div>
              <div class="search-icon">
                <img src="@/assets/search.svg" alt="" />
              </div>
            </div>
          </div>
        </div>
        <div class="filter-box-icon-mob">
          <img
            src="@/assets/filter-icon.svg"
            class="img-fluid"
            alt="filter-icon"
            loading="lazy"
          />
          <div class="number">2</div>
        </div>
        <div class="for-sell-box for-sell-box-main">
          <select class="select-field">
            <option value="" selected disabled>Select Type</option>
            <option value="for-sale">For Sale</option>
            <option value="for-rent">For Rent</option>
            <option value="sold">Sold</option>
            <option value="under-offer">Under Offer</option>
            <option value="foreclosure">Foreclosure</option>
            <option value="coming-soon">Coming Soon</option>
          </select>
        </div>
        <div class="for-sell-box typ-price-box">
          <select class="select-field">
            <option value="" selected disabled>Price</option>
            <option value="100000">100,000</option>
            <option value="2000000">2,000,000</option>
            <option value="3000000">3,000,000</option>
            <option value="4000000">4,000,000</option>
          </select>
        </div>
        <div class="for-sell-box typ-bed-box">
          <select class="select-field">
            <option value="" selected disabled>Beds & Baths</option>
            <option value="">2 BHK</option>
            <option value="">3 BHK</option>
            <option value="">4 BHK</option>
          </select>
        </div>
        <div class="for-sell-box typ-property-box">
          <select class="select-field">
            <option value="" selected disabled>Property Type</option>
            <option value="">Commercial</option>
            <option value="">Residential</option>
          </select>
        </div>
        <div class="filter-box">
          <button>
            <span class="icon icon-filter"></span>
            Filters
          </button>
        </div>
        <div class="saved-box">
          <button>
            <span class="icon icon-pencil"></span>
            Saved
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
