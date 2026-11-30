<template>
  <div class="py-10" id="societies-a-z">
    <div v-if="title" class="mb-4">
      <h2 class="text-3xl font-bold">{{ title }}</h2>
    </div>
    <div class="justify-center">
      <div v-if="!selectedcategory" class="input-group flex">
        <input
          class="search form-control w-full border border-black p-2"
          type="text"
          aria-label="search for an activity"
          name="search"
          placeholder="Search..."
          :value="Search"
          @input="search($event)"
        />
        <div class="input-group-append">
          <button
            type="submit"
            aria-label="Submit"
            class="btn btn-block btn-secondary h-full w-full bg-black px-1"
            @click="getGroups()"
          >
            <FontAwesomeIcon
              icon="fa-solid fa-search"
              class="h-8 w-8 p-2 text-white"
            />
          </button>
        </div>
      </div>
      <div class="relative mt-6 flex pb-4">
        <div class="w-full" v-if="Search.trim()">
          <h3 class="text-center text-3xl font-semibold">Search Results</h3>
        </div>
        <div
          class="w-full max-w-4xl text-center"
          v-if="!Search.trim() && ParentCategories.length > 0"
        >
          <div class="">
            <h3 class="sr-only">Filters</h3>
            <div v-if="ParentCategories.length > 1">
              <ul class="grid grid-cols-1 gap-4 md:grid-cols-3">
                <li
                  v-for="Parent in ParentCategories"
                  @click.prevent="
                    SelectedParent = Parent;
                    SelectedCategory = '';
                    getGroups();
                  "
                  class=""
                  :key="Parent.id"
                >
                  <a
                    :class="{
                      '!btn-student-life-active':
                        SelectedParent.id === Parent.id,
                    }"
                    class="btn-student-life flex h-full w-full justify-center border-2 border-none px-4 py-2"
                  >
                    <h3>{{ Parent.name }}</h3>
                  </a>
                </li>
              </ul>
            </div>
            <ul class="mt-6 flex flex-wrap gap-2" v-if="SelectedParent">
              <li
                class=""
                @click.prevent="
                  SelectedCategory = '';
                  getGroups();
                "
              >
                <a
                  :class="{
                    '!btn-student-life-active': SelectedCategory === '',
                  }"
                  href="#"
                  class="btn-student-life flex justify-center px-4 py-2"
                >
                  <h4>All</h4>
                </a>
              </li>
              <li
                v-for="Category in filteredCategories"
                @click.prevent="
                  SelectedCategory = Category;
                  getGroups();
                "
                class=""
                :key="Category.id"
              >
                <a
                  :class="{
                    '!btn-student-life-active':
                      SelectedCategory.id === Category.id,
                  }"
                  class="btn-student-life flex justify-center px-4 py-2"
                  :href="'/student-life/clubs-and-socs?category=' + Category.id"
                >
                  <h4>{{ Category.name }}</h4>
                </a>
              </li>
            </ul>
          </div>
        </div>
      </div>
      <div v-if="Groups.length == 0 && !loading" class="">
        <h2 class="mt-16 mb-4 text-center text-2xl font-semibold">
          No groups found
        </h2>
      </div>
      <div class="a-z-wrap mt-10" v-if="!loading">
        <Tile
          v-for="Group in Groups"
          :key="Group.id"
          :id="Group.id"
          :url="'/activities/view/' + Group.url_name"
          :title="Group.name"
          :image="Group.thumbnail_url || defaultTileFor(Group)"
          section="student-life"
          :wishlist="wishlist"
        />
      </div>
      <div class="a-z-wrap mt-10" v-else>
        <Tile v-for="Item in PerPage" :key="Item" :loading="true" />
      </div>
      <Pagination
        :array="Groups"
        :load-page="loadPage"
        :page="Page"
        :more-results="MoreResults"
        :previous-results="PreviousResults"
        :loading="loading"
      />
    </div>
  </div>
</template>
<script>
import Tile from "../Tile/tile.ce.vue";
import Pagination from "../Pagination/pagination.ce.vue";
import axios from "../../_common/axios.mjs";
import { FontAwesomeIcon } from "@fortawesome/vue-fontawesome";
import { library } from "@fortawesome/fontawesome-svg-core";
import { faSearch } from "@fortawesome/free-solid-svg-icons";

library.add(faSearch);

// Default web tiles for sport clubs that have no thumbnail of their own.
// Societies fall through to the standard placeholder (randomImage) as before.
const UNI_SPORT_TILE =
  "https://assets-cdn.sums.digital/YU/website/img/placeholders/500x500_WEB_TILES_YSU.jpg";
const COLLEGE_SPORT_TILE =
  "https://assets-cdn.sums.digital/YU/website/img/placeholders/500x500_WEB_TILES_YSU_College_Sport.jpg";

// Uni sport clubs sit under category 1 ("Sports").
const UNI_SPORT_CATEGORY_ID = 1;
// College sport categories, matching the college mapping in activity-page.ce.vue.
const COLLEGE_SPORT_CATEGORY_IDS = [
  12, 23, 30, 31, 32, 33, 34, 35, 36, 37, 38, 45, 46,
];

export default {
  props: {
    siteid: {
      type: String,
      default: null,
    },
    selectedparents: {
      type: String,
      default: null,
    },
    selectedcategory: {
      type: Number,
      default: null,
    },
    title: {
      type: String,
      default: null,
    },
    wishlist: {
      type: Boolean,
      default: false,
    },
  },
  components: {
    Tile,
    Pagination,
    FontAwesomeIcon,
  },
  data() {
    return {
      Categories: [],
      CategoryIDs: "",
      ParentCategories: [],
      Groups: [],
      SelectedCategory: "",
      SelectedParent: "",
      SelectedParents: [],
      Search: "",
      Page: 1,
      PerPage: 24,
      Pages: [],
      MoreResults: false,
      PreviousResults: false,
      loading: true,
    };
  },
  created() {
    var self = this;
    self.loading = true;
    if (self.selectedparents) {
      self.SelectedParents = self.selectedparents.split(",");
    } else if (self.selectedcategory) {
      self.CategoryIDs = self.selectedcategory;
    } else {
      self.SelectedParents = "2,24";
    }
    //check if looking for a specific activity, search, etc...
    let urlParams = new URLSearchParams(window.location.search);
    if (urlParams.has("search")) {
      self.Search = urlParams.get("search");
    }
    //if we already have a category, don't get more info
    if (!self.selectedcategory) {
      //filters, category and page come back from the URL (see syncUrl)
      let restore = {
        parent: urlParams.get("parent"),
        category: urlParams.get("category"),
        page: parseInt(urlParams.get("page"), 10) || 1,
      };
      //Get parents and categories together so a saved selection can be matched
      let parentsRequest = axios.get(
        "https://pluto.sums.digital/api/groups/categories?sortBy=name&isParent=1",
        {
          headers: {
            "X-Site-Id": self.siteid,
          },
        },
      );
      let categoriesRequest = axios.get(
        "https://pluto.sums.digital/api/groups/categories?sortBy=name&isParent=0&parentIds=" +
          self.selectedparents,
        {
          headers: {
            "X-Site-Id": self.siteid,
          },
        },
      );
      Promise.all([parentsRequest, categoriesRequest])
        .then(function ([parentsResponse, categoriesResponse]) {
          parentsResponse.data.forEach((category) => {
            if (self.SelectedParents.includes(category.id.toString())) {
              self.ParentCategories = [...self.ParentCategories, category];
            }
          });
          self.Categories = categoriesResponse.data;
          let idArray = self.Categories.map(function (item) {
            return item["id"];
          });
          self.CategoryIDs = idArray.join();
          self.restoreSelection(restore);
          self.getGroups(restore.page > 1);
        })
        .catch(function (error) {
          console.error(error);
          self.loading = false;
        });
    } else {
      self.getGroups();
    }
  },
  methods: {
    defaultTileFor(group) {
      const categoryId = group && group.activity_category_id;
      if (COLLEGE_SPORT_CATEGORY_IDS.includes(categoryId)) {
        return COLLEGE_SPORT_TILE;
      }
      if (categoryId === UNI_SPORT_CATEGORY_ID) {
        return UNI_SPORT_TILE;
      }
      return null;
    },
    /**
     * Fetch groups from API
     * @param bool append - are we getting more groups to append to the current list?
     */
    getGroups: function (append = false) {
      let self = this;
      if (self.ParentCategories.length == 1) {
        self.SelectedParent = self.ParentCategories[0];
      }
      if (!append) {
        self.Page = 1;
        self.Pages = [1];
      }
      let parameters =
        "sortBy=name&perPage=" + self.PerPage + "&page=" + self.Page;
      //add relevant parameters to the group search
      if (self.CategoryIDs) {
        parameters += "&categoryIds=" + self.CategoryIDs;
      }
      // The API returns 422 for a search of only spaces
      const term = self.Search.trim();
      if (term) {
        parameters += "&searchTerm=" + encodeURIComponent(term);
        self.SelectedCategory = self.SelectedParent = "";
      } else if (self.SelectedCategory) {
        parameters += "&categoryId=" + self.SelectedCategory.id;
      } else if (self.SelectedParent) {
        parameters += "&parentCategoryId=" + self.SelectedParent.id;
      }
      self.syncUrl();
      axios
        .get("https://pluto.sums.digital/api/groups?" + parameters, {
          headers: {
            "X-Site-Id": self.siteid,
          },
        })
        .then(function (response) {
          self.Groups = response.data.data;
          //If the API says there are more results (ie another page), update the template accordingly
          if (response.data.next_page_url) {
            self.MoreResults = true;
          } else {
            self.MoreResults = false;
          }
          if (response.data.prev_page_url) {
            self.PreviousResults = true;
          } else {
            self.PreviousResults = false;
          }
          self.loading = false;
        })
        .catch(function (error) {
          console.error("Failed to load groups", error);
          self.loading = false;
        });
    },
    /**
     * Re-select the parent tab, category and page saved in the URL
     * @param object restore - parent id, category id and page from the URL
     */
    restoreSelection(restore) {
      let self = this;
      if (self.Search.trim()) {
        return;
      }
      let category = self.Categories.find(
        (item) => String(item.id) === restore.category,
      );
      let parent = self.ParentCategories.find(
        (item) =>
          String(item.id) === restore.parent ||
          (category && item.id === category.parent_id),
      );
      if (parent) {
        self.SelectedParent = parent;
        if (category && category.parent_id === parent.id) {
          self.SelectedCategory = category;
        }
      }
      if (restore.page > 1) {
        self.Page = restore.page;
        self.Pages = [restore.page];
      }
    },
    /**
     * Keep the URL in step with the filters so Back returns to the same view
     */
    syncUrl() {
      if (this.selectedcategory) {
        return;
      }
      let params = new URLSearchParams(window.location.search);
      let setParam = (key, value) => {
        if (value) {
          params.set(key, value);
        } else {
          params.delete(key);
        }
      };
      setParam("search", this.Search.trim());
      setParam(
        "parent",
        this.ParentCategories.length > 1 && this.SelectedParent
          ? this.SelectedParent.id
          : "",
      );
      setParam(
        "category",
        this.SelectedCategory ? this.SelectedCategory.id : "",
      );
      setParam("page", this.Page > 1 ? this.Page : "");
      let query = params.toString();
      let url =
        window.location.pathname +
        (query ? "?" + query : "") +
        window.location.hash;
      window.history.replaceState(window.history.state, "", url);
    },
    loadPage(pageNumber = null) {
      if (pageNumber) {
        this.Page = pageNumber;
      } else {
        this.Page++;
      }
      this.Pages.indexOf(this.Page) === -1 ? this.Pages.push(this.Page) : "";
      this.getGroups(true);
    },
    search(event) {
      this.Search = event.target.value;
      this.getGroups();
    },
  },
  computed: {
    filteredCategories() {
      let self = this;
      return this.Categories.filter((category) => {
        if (self.SelectedParent) {
          return category.parent_id == self.SelectedParent.id;
        }
      });
    },
  },
};
</script>
