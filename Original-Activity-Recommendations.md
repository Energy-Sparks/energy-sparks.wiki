Some historical notes on how the activity recommendations section on the old Teacher dashboard worked.

From the `Teachers::SchoolsController`:

```
    def setup_activity_suggestions
      @activities_count = @school.activities.count
      suggester = NextActivitySuggesterWithFilter.new(@school, activity_type_filter)
      @activities_from_programmes = suggester.suggest_from_programmes.limit(1)
      @activities_from_alerts = suggester.suggest_from_find_out_mores.sample(1)
      if @activities_from_programmes.empty?
        started_programmes = @school.programmes.active
        @suggested_programme = ProgrammeType.active.where.not(id: started_programmes.map(&:programme_type_id)).sample
      end
      cards_filled = [@activities_from_programmes + @activities_from_alerts + [@suggested_programme]].flatten.compact.size
      @activities_from_activity_history = suggester.suggest_from_activity_history.slice(0, (3 - cards_filled))
    end
```

Which relies on the methods in `ActivityTypeFilterable`:

From the `teachers/show.html.erb` template:

```
<div class="card-deck">
  <div class="card border-0">
    <h3 class="p-2">Try these next&hellip;</h3>
  </div>
  <div class="card border-0">
  </div>
  <div class="card border-0 d-block d-sm-none d-md-block">
    <% if @activities_from_programmes.empty? && @suggested_programme.present? %>
      <h3 class="p-2">Or, start a programme&hellip;</h3>
    <% end %>
  </div>
</div>

<%= render 'teachers/schools/activities_and_actions',
      school: @school,
      activities: @activities,
      activities_from_programmes: @activities_from_programmes,
      activities_from_alerts: @activities_from_alerts,
      suggested_programme: @suggested_programme,
      activities_from_activity_history: @activities_from_activity_history %>
```

From the `_activities_and_actions.html.erb`

```
<div class="card-deck activities">
  <% activities_from_activity_history.each do |activity_type| %>
    <%= render 'activity_types/card', activity_type: activity_type, school: @school, based_on: 'previous activities' %>
  <% end %>

  <div class="w-100 d-none d-sm-block d-md-none"><!-- wrap every 2 on sm--></div>

  <% activities_from_alerts.each do |activity_type| %>
    <%= render 'activity_types/card', activity_type: activity_type, school: @school, based_on: 'your alerts' %>
  <% end %>

  <div class="w-100 d-none d-sm-block d-md-none"><h3 class="p-2 ml-2">Or, start a programme&hellip;</h3></div>

  <% if activities_from_programmes.empty? && @suggested_programme.present? %>

    <div class="card mb-2 programme">
      <div class="card-body">
        <%= link_to school_programme_type_path(school, @suggested_programme) do %>
          <h4 class="card-title"><%= suggested_programme.title %></h4>
          <p class="card-text">
            <%= suggested_programme.short_description %>
          </p>
        <% end %>
      </div>
      <div class="card-footer">
        <span class="bg-positive btn rounded-pill">
          <strong><%= suggested_programme.activity_types.count %>
            <span class="small text-uppercase">
              <%= 'activity'.pluralize(suggested_programme.activity_types.count) %>
            </span>
          </strong>
        </span>
      </div>
    </div>

  <% else %>

    <% activities_from_programmes.each do |activity_type| %>
      <%= render 'activity_types/card', activity_type: activity_type, school: @school, based_on: 'your programmes' %>
    <% end %>

  <% end %>

</div>

<% if can?(:manage, Activity) || can?(:create, Observation) || can?(:start_programme, school) %>
  <div class="card-deck actions">
    <% if can?(:manage, Activity) %>
      <div class="card mb-2 text-center">
        <%= link_to 'Choose another activity', suggest_activity_school_path(school), class: 'btn btn-outline-dark rounded-pill font-weight-bold' %>
      </div>
    <% end %>
    <% if can?(:create, Observation) %>
      <div class="card mb-2">
        <%= link_to 'Record an energy saving action', new_school_action_path(school), class: 'btn btn-outline-dark rounded-pill font-weight-bold' %>
      </div>
    <% end %>
    <% if can?(:start_programme, school) %>
      <div class="card mb-2">
        <%= link_to 'Choose another programme', school_programme_types_path(school), class: 'btn btn-outline-dark rounded-pill font-weight-bold' %>
      </div>
    <% end %>
  </div>
<% end %>
```

