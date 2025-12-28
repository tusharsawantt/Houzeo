<template>
  <AppHeader/>
  <FilterBar/>
  <PropertyListings/>
  <AppFooter/>
  
</template>

<script>
import AppHeader from "./components/AppHeader.vue";
import FilterBar from "./components/FilterBar.vue";
import PropertyListings from "./components/PropertyListings.vue";
import AppFooter from "./components/AppFooter.vue";


export default {
  components: {
    AppHeader,
    FilterBar,
    PropertyListings,
    AppFooter
  }
};
</script>

