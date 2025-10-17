<script setup>
import { ref, computed } from "vue";
import { items } from "./movies.json";
/*
 This is an Icon that you can use to represent the stars if you like
 otherwise you could just use a simple ⭐️ emoji, or * character.
*/
import { StarIcon } from "@heroicons/vue/24/solid";
const movies = ref(items);
const yesstar = "yes-star";
const nostar = "no-star";
const disabledbutton = "disabled-button";
const idnow = ref(items.length);

const averagerating = computed(() => {
  const init = 0;
  if (movies.value.length==0) return 0;
  const ratingssum = movies.value.reduce((total, curr) => total + curr.rating, init);
  return +(ratingssum/movies.value.length).toFixed(2);
});

</script>

<template>
  <!-- This is where your template goes	-->
  <div style="display: flex;">
    <div id="movie-stats">Total movies: {{ movies.length }} / Average rating: {{ averagerating }}</div>
    <button id="rating-remover" class="good-button" @click="movies.map((movie) => movie.rating=0)">Remove Ratings</button>
    <button id="movie-adder" class="good-button">Add Movie</button>
  </div>
  <div id="movie-container">
    <div class="movie-slide" v-for="movie in movies" :key="movie.id">
      <div class="image-container">
        <img :src="movie.image" alt="../public/favicon.ico"/>
        <StarIcon :class="[movie.rating==0 ? nostar : yesstar]"/>
        <p>{{ movie.rating==0 ? "-" : movie.rating }}</p>
      </div>

      <div class="info-container">
        <h1>{{ movie.name }}</h1>
        <p class="movie-genres">Genre: {{ movie.genres.join(', ') }}</p>
        <p class="movie-description">Description: {{ movie.description }}</p>

        <div class="stars">
          Rating: ({{ movie.rating }}/5)

          <button v-for="n in 5" :key="n" :class="{[disabledbutton]: n==movie.rating}" @click="movie.rating=n" >
            <StarIcon :class="[n>movie.rating ? nostar : yesstar]"/>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
#movie-container {
  height: 100%;
  display: grid;
  grid-template-columns: auto auto auto;
  column-gap: 30px;
  row-gap: 30px;
  justify-content: center;
}

#movie-stats {
  color: white;
  margin-bottom: 20px;
  margin-left: 50px;
  margin-top: 20px;
}

#rating-remover {
  margin-left: auto;
}

.yes-star {
  fill: goldenrod;
}

.no-star {
  fill: grey;
}

.movie-slide {
  width: 350px;
  height: 650px;
  background: white;
  display: flex;
  flex-direction: column;
}

.image-container {
  width: 100%;
  height: 458px;
  position: relative;

  img {
    position: absolute;
    width: 350px;
    height: 458px;
    object-fit: cover;
    object-position: top;
  }

  svg {
    position: absolute;
    width: 50px;
    height: 50px;
    right: 0;
  }

  p {
    position: absolute;
    width: 50px;
    height: 50px;
    right: 0;
    display: flex;
    justify-content: center;
    align-items: center;
  }
}

.info-container{
  margin-left: 14px;
  margin-right: 14px;
  margin-top: 10px;
  flex: 1;
  position: relative;

  h1 {
    font-weight: bold;
    font-size: 20px;
  }

  p {
    margin-top: 5px;
    font-size: 13px;
  }
}
    
.stars {
  display: flex;
  gap: 5px;
  position: absolute;
  bottom: 0;
  margin-bottom: 8px;

  button svg {
    width: 20px;
  }
}

.disabled-button {
  cursor: not-allowed;
}

.good-button {
  appearance: none;
  background-color: #2ea44f;
  border: 1px solid rgba(27, 31, 35, .15);
  border-radius: 6px;
  box-shadow: rgba(27, 31, 35, .1) 0 1px 0;
  box-sizing: border-box;
  color: #fff;
  cursor: pointer;
  display: inline-block;
  font-family: -apple-system,system-ui,"Segoe UI",Helvetica,Arial,sans-serif,"Apple Color Emoji","Segoe UI Emoji";
  font-size: 14px;
  font-weight: 600;
  line-height: 20px;
  margin-bottom: 20px;
  margin-right: 50px;
  margin-top: 20px;
  padding: 6px 16px;
  position: relative;
  text-align: center;
  text-decoration: none;
  user-select: none;
  -webkit-user-select: none;
  touch-action: manipulation;
  vertical-align: middle;
  white-space: nowrap;


}

.good-button:focus:not(:focus-visible):not(.focus-visible) {
  box-shadow: none;
  outline: none;
}

.good-button:hover {
  background-color: #2c974b;
}

.good-button:focus {
  box-shadow: rgba(46, 164, 79, .4) 0 0 0 3px;
  outline: none;
}

.good-button:disabled {
  background-color: #94d3a2;
  border-color: rgba(27, 31, 35, .1);
  color: rgba(255, 255, 255, .8);
  cursor: default;
}

.good-button:active {
  background-color: #298e46;
  box-shadow: rgba(20, 70, 32, .2) 0 1px 0 inset;
}

</style>