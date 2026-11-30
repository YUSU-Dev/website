<template>
  <ActivitiesHeroBanner
    v-if="loading"
    :group="Activity.name"
    :id="Activity.id"
    image="https://assets-cdn.sums.digital/YU/website/img/Banners/1500x400_Web_Banners_General.jpg"
    :logo="Activity.thumbnail_url"
    :category="Activity.category"
  />
  <ActivitiesHeroBanner
    v-if="!loading"
    :group="Activity.name"
    :id="Activity.id"
    image="https://assets-cdn.sums.digital/YU/website/img/Banners/1500x400_Web_Banners_General.jpg"
    :logo="Activity.thumbnail_url"
    :category="Activity.category"
    :constitution="constitution"
  />
  <ActivityBreadcrumb
    v-if="!loading"
    :category-name="Activity.category"
    :category-id="Activity.activity_category_id"
    :group-name="Activity.name"
    :group-url="Activity.url_name"
  />
  <div class="container mx-auto">
    <GroupPage :group-id="activityid" :page-url="pageurl" />
  </div>
</template>
<script>
import ActivitiesHeroBanner from "../../../components/ActivitiesHeroBanner/activitiesherobanner.ce.vue";
import ActivityBreadcrumb from "../../../components/activity-breadcrumb/activity-breadcrumb.ce.vue";
import GroupPage from "../../../components/group-page/group-page.ce.vue";
import axios from "../../../_common/axios.mjs";
export default {
  props: {
    activityid: {
      type: Number,
      default: null,
    },
    siteid: {
      type: String,
      default: null,
    },
    pageurl: {
      type: String,
      default: null,
    },
    constitution: {
      type: String,
      default: null,
    },
  },
  components: {
    ActivitiesHeroBanner,
    ActivityBreadcrumb,
    GroupPage,
  },
  data() {
    return {
      Activity: {},
      loading: true,
    };
  },
  created() {
    var self = this;
    self.loading = true;
    axios
      .all([
        axios.get("https://pluto.sums.digital/api/groups/" + self.activityid, {
          headers: {
            "X-Site-Id": self.siteid,
          },
        }),
        axios.get("https://pluto.sums.digital/api/groups/categories", {
          headers: {
            "X-Site-Id": self.siteid,
          },
        }),
      ])
      .then(
        axios.spread((response1, response2) => {
          self.Activity = response1.data;
          // Inactive categories are missing from this list
          const category = Array.isArray(response2.data)
            ? response2.data.find(
                (item) => item.id === self.Activity.activity_category_id,
              )
            : null;
          self.Activity.category = category?.name;
          self.loading = false;
        }),
      )
      .catch(function (error) {
        console.error("Failed to load activity", error);
        self.loading = false;
      });
  },
  methods: {
    wrapURL(URL) {
      return "'" + URL + "'";
    },
  },
};
</script>
